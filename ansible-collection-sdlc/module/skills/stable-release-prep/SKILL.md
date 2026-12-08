---
name: stable-release-prep
description: >
  Prepares an Ansible collection release on a stable branch. Use this skill when
  stable-release-analyze has identified a version and you need to create a prep
  branch, update galaxy.yml, generate changelog entries, and run
  antsibull-changelog release.
user-invocable: false
---

# Skill: stable-release-prep

## Purpose

Prepare a release branch for an Ansible collection on a stable branch workflow.
Creates `prep_vX.Y.Z` branch, updates galaxy.yml, generates release summary fragment,
and runs antsibull-changelog to produce CHANGELOG.rst.

## When to Invoke

TRIGGER when:

- User asks to "prepare release" after analyzing stable branches
- After `/release-analyze` identifies a pending release
- User requests to "create release branch" or "update version"
- Before running quality checks (lint/sanity) for a release

DO NOT TRIGGER when:

- Performing full release (use `release` skill instead)
- Just analyzing (use `release-analyze` skill instead)
- Reviewing a PR (use `pr-review` skill instead)

## Inputs

- `collection`: collection name (e.g., `amazon.aws`) or path. Defaults to current directory.
- `version`: target release version (e.g., `1.0.1`). Required.
- `branch`: stable branch to release from (e.g., `stable-1`). Required.
- `summary` (optional): custom release summary text
- `release-date` (optional): custom release date in YYYY-MM-DD format. Defaults to today's date.

## Release Date Parameter

The `--release-date` parameter allows you to set a custom date in `changelogs/changelog.yaml`:

**Use cases:**

- **Future-dated releases**: Preparing today but scheduling for a specific future date
- **Backdating**: Recreating/fixing a release and preserving the original date
- **Coordinated releases**: Multiple collections releasing on the same date
- **Release freeze scenarios**: Preparing before a freeze but dating for after

**Examples:**

```bash
# Use today's date (default)
/stable-release-prep --version 1.0.1 --branch stable-1

# Future release (prepare today, release June 15)
/stable-release-prep --version 1.0.1 --branch stable-1 --release-date 2026-06-15

# Preserve original date when recreating a release
/stable-release-prep --version 1.0.1 --branch stable-1 --release-date 2026-04-22

# Coordinated release across collections
/stable-release-prep --version 2.0.0 --branch stable-2 --release-date 2026-07-01
```

## Prerequisites

- Python 3.8+
- antsibull-changelog (auto-installed in virtual environment)
- ansible-core (auto-installed in virtual environment)
- Git repository with configured `upstream` remote
- Clean working tree on stable branch

## Virtual Environment Management

This skill supports shared virtual environments for better coordination with the release orchestrator.

**Priority order:**

1. Use `ANSIBLE_RELEASE_VENV` if provided by orchestrator (fastest - no installation)
2. Create skill-specific `.venv` if not (fallback for standalone use)

The virtual environment includes:

- antsibull-changelog (for changelog generation)
- ansible-core (provides ansible-doc for changelog)
- PyYAML (for fragment parsing)

## Release Preparation Steps

### Step 1 — Setup virtual environment and install dependencies

Checks for shared venv from orchestrator first.

```bash
# Check if orchestrator provided a shared venv
if [ -n "$ANSIBLE_RELEASE_VENV" ] && [ -d "$ANSIBLE_RELEASE_VENV" ]; then
  echo "✓ Using shared virtual environment: $ANSIBLE_RELEASE_VENV"
  source "$ANSIBLE_RELEASE_VENV/bin/activate"
else
  echo "Creating skill-specific virtual environment..."
  cd SKILL_DIR && \
  python3 -m venv .venv 2>/dev/null || true && \
  source .venv/bin/activate && \
  if command -v uv &> /dev/null; then
    uv pip install antsibull-changelog ansible-core pyyaml
  else
    pip install --quiet --upgrade pip && \
    pip install --quiet antsibull-changelog ansible-core pyyaml
  fi
  echo "✓ Skill venv created"
fi
```

Replace `SKILL_DIR` with the directory containing this skill's scripts folder.

### Step 2 — Determine collection path and sync base branch

If collection name provided (e.g., `amazon.aws`):

```bash
NAMESPACE=$(echo "COLLECTION" | cut -d. -f1)
NAME=$(echo "COLLECTION" | cut -d. -f2)
COLLECTION_PATH="${ANSIBLE_COLLECTIONS_PATH:-$HOME/dev/collections/ansible_collections}/$NAMESPACE/$NAME"
```

If in collection directory:

```bash
COLLECTION_PATH=$(pwd)
[ -f "galaxy.yml" ] || { echo "Error: Not an Ansible collection"; exit 2; }
```

Sync with upstream:

```bash
cd "$COLLECTION_PATH" && \
git checkout BRANCH && \
git pull upstream BRANCH
```

### Step 3 — Validate parameters

Extract current version from galaxy.yml:

```bash
CURRENT_VERSION=$(grep '^version:' galaxy.yml | awk '{print $2}' | tr -d '"')
```

Verify new version is higher than current:

```bash
# Compare versions - VERSION must be > CURRENT_VERSION
# If not, exit with error
```

### Step 4 — Create prep branch

```bash
git checkout -b prep_vVERSION
```

Example: `prep_v1.0.1`

### Step 5 — Update galaxy.yml version

Use the Edit tool or sed to update the version field:

```bash
sed -i.bak "s/^version: .*/version: VERSION/" galaxy.yml
```

Or use the update-galaxy-version.py script:

```bash
cd SKILL_DIR && source .venv/bin/activate && \
./scripts/update-galaxy-version.py COLLECTION_PATH VERSION
```

**IMPORTANT**: For `amazon.aws` and `community.aws` collections only, also update the version constant:

```bash
# Update AMAZON_AWS_COLLECTION_VERSION in plugins/module_utils/common.py
sed -i.bak "s/AMAZON_AWS_COLLECTION_VERSION = .*/AMAZON_AWS_COLLECTION_VERSION = \"VERSION\"/" plugins/module_utils/common.py
```

Or use the Edit tool to update line 7 in `plugins/module_utils/common.py`:

```python
AMAZON_AWS_COLLECTION_VERSION = "VERSION"
```

**IMPORTANT**: For `kubernetes.core` and `community.okd` collections only, also update:

```bash
# Update VERSION in Makefile
sed -i.bak "s/^VERSION = .*/VERSION = VERSION/" Makefile

# Update version in README.md installation example
sed -i.bak "s/version: [0-9].*/version: VERSION/" README.md
```

Or use the Edit tool to update:
- `Makefile` line 2: `VERSION = VERSION`
- `README.md` requirements.yml snippet: `version: VERSION`

### Step 6 — Create release summary fragment

**CRITICAL**: Module and plugin names MUST be wrapped in double backticks (\`\`name\`\`).

**CRITICAL**: Use `>` (folded block scalar), NOT `|` (literal block scalar) for release_summary to avoid blank lines in changelog.yaml.

Create `changelogs/fragments/VERSION.yml`:

```yaml
release_summary: >-
  This patch release includes bugfixes for the ``module_name`` module
  and improvements to the ``other_module`` module for better error handling.
```

Auto-generation logic:

1. Parse existing fragments to understand changes
2. Run `git diff LAST_TAG..HEAD --stat` to detect modified files
3. Extract module names from `plugins/modules/` changes
4. Generate appropriate summary based on fragment types:
   - Only bugfixes → "This patch release includes bugfixes for..."
   - Minor changes → "This minor release adds new features to..."
   - Breaking changes → "This major release includes breaking changes to..."

Use the generate-release-summary.py script:

```bash
cd SKILL_DIR && source .venv/bin/activate && \
./scripts/generate-release-summary.py COLLECTION_PATH VERSION
```

### Step 7 — Run antsibull-changelog release

Uses helper script to handle blocking IO requirement.

```bash
cd COLLECTION_PATH && \
SKILL_DIR/scripts/run-antsibull-changelog.sh release --version VERSION \
  ${RELEASE_DATE:+--date "$RELEASE_DATE"}
```

**Why the helper script:**
antsibull-changelog (via ansible-core) requires blocking IO on file descriptors.
The helper script (`scripts/run-antsibull-changelog.sh`) automatically sets this up,
eliminating the need for inline Python wrappers.

**Parameters:**

- `--version VERSION`: Required - the version to release
- `--date YYYY-MM-DD`: Optional - custom release date (defaults to today)

This will:

- Process all fragment YAML files in `changelogs/fragments/`
- Generate/update `CHANGELOG.rst`
- Update `changelogs/changelog.yaml` (with custom date if provided)
- Delete processed fragment files (except VERSION.yml release summary)

### Step 8 — Verify and fix changelog generation

Check that CHANGELOG.rst was updated:

```bash
grep -q "vVERSION" CHANGELOG.rst || {
  echo "Error: CHANGELOG.rst not updated";
  exit 1;
}
```

Check that changelog.yaml has new release entry:

```bash
grep -q "VERSION:" changelogs/changelog.yaml || {
  echo "Error: changelog.yaml not updated";
  exit 1;
}
```

**CRITICAL**: Fix common antsibull-changelog bugs. See
[references/changelog-validation.md](references/changelog-validation.md) for indentation
fixes, line-length limits, and `.plugin-cache.yaml` cleanup.

**Validate changelog changes**:

```bash
# CHANGELOG.rst should ONLY add new version section at top
echo "=== Checking CHANGELOG.rst ==="
git diff CHANGELOG.rst | head -50

# changelog.yaml should have new release entry in correct order
echo ""
echo "=== Checking changelog.yaml ==="
git diff changelogs/changelog.yaml | grep -A 5 "^+.*VERSION:"

echo ""
echo "=== Verifying version order in changelog.yaml ==="
# Verify VERSION is the last (newest) version in the file
LAST_VERSION=$(grep -E '^\s+[0-9]+\.[0-9]+\.[0-9]+:' changelogs/changelog.yaml | tail -1 | grep -oE '[0-9]+\.[0-9]+\.[0-9]+')
echo "Last version in changelog.yaml: $LAST_VERSION"

if [ "$LAST_VERSION" = "VERSION" ]; then
  echo "✓ VERSION is the newest version (last in file)"
else
  echo "✗ ERROR: VERSION should be last but found $LAST_VERSION"
  echo "This indicates a version ordering issue"
  exit 1
fi

# Verify it comes after the previous version in the same series
MAJOR_MINOR=$(echo "VERSION" | grep -oE '^[0-9]+\.[0-9]+')
PREV_VERSION=$(grep -E "^\s+${MAJOR_MINOR}\.[0-9]+:" changelogs/changelog.yaml | tail -2 | head -1 | grep -oE '[0-9]+\.[0-9]+\.[0-9]+')
if [ -n "$PREV_VERSION" ]; then
  echo "✓ Previous version in series: $PREV_VERSION"
  echo "✓ New version added: VERSION"
fi
```

**Review the output:**

1. **CHANGELOG.rst**: Should only show additions (+) at the top for vVERSION. No changes to previous releases.

2. **changelog.yaml**: Should show new VERSION entry.

3. **Version order**: Verify VERSION is the last (newest) entry and follows the previous version in its series

**Red flags** (stop and investigate):
- Changes to existing release notes in CHANGELOG.rst
- Missing VERSION entry in changelog.yaml
- Versions out of SemVer order (indicates YAML lexicographic sorting issue)
- Unexpected modifications to other release versions
- Large formatting changes in changelog.yaml (flag for release owner review)

### Step 9 — Display changes and next steps

Show what was changed:

```bash
git status --short
git diff --stat
```

**CONFIRM:** Present the changes to the user:

- galaxy.yml version update
- New release summary fragment
- Updated CHANGELOG.rst
- Updated changelog.yaml
- Deleted fragment files
- (amazon.aws/community.aws only) Updated plugins/module_utils/common.py AMAZON_AWS_COLLECTION_VERSION
- (kubernetes.core/community.okd only) Updated Makefile VERSION and README.md version

Ask the user to confirm the changes look correct before proceeding.

Provide next steps:

1. Review changes: `git diff`
2. Generate docs: `/docs-generate`
3. Run quality checks: `/lint` and `/sanity`
4. Stage and commit changes:
   ```bash
   # IMPORTANT: Stage only release files explicitly (never use git add -A)
   # This prevents accidentally including untracked files
   git add CHANGELOG.rst changelogs/changelog.yaml galaxy.yml changelogs/fragments/
   
   # For amazon.aws and community.aws collections, also add:
   # git add plugins/module_utils/common.py
   
   # For kubernetes.core and community.okd collections, also add:
   # git add Makefile README.md
   
   git commit -m "Release vVERSION"
   ```
5. Push: `git push origin prep_vVERSION`

## Release Summary Formatting Rules

See [references/release-summary-formatting.md](references/release-summary-formatting.md) for
backtick formatting, block scalar guidance, and module name detection.

## Configuration

Optional environment variables (read from `~/.ansible-release.conf` if present):

```bash
export ANSIBLE_COLLECTIONS_PATH="~/dev/collections/ansible_collections"

# Remote name for canonical repository (default: "upstream")
# Set to "origin" if you use different remote naming convention
export REMOTE_UPSTREAM="upstream"

# Shared virtual environment (set by stable-release orchestrator)
export ANSIBLE_RELEASE_VENV="/path/to/shared/.venv"
```

**Note on remote naming**: This skill assumes the standard fork-and-pull workflow where:

- `upstream` = canonical repository (e.g., ansible-collections/amazon.aws)
- `origin` = your fork

If you use a different convention (e.g., `origin` for canonical, your fork as a different remote), set `REMOTE_UPSTREAM="origin"`.

## Troubleshooting

### "antsibull-changelog command not found"

The venv setup should prevent this. If it occurs:

```bash
cd SKILL_DIR && source .venv/bin/activate && \
pip install antsibull-changelog ansible-core
```

### "antsibull-changelog: blocking IO error"

This should no longer occur with the helper script. If you see it:

```bash
# Verify helper script exists and is executable
ls -la SKILL_DIR/scripts/run-antsibull-changelog.sh
chmod +x SKILL_DIR/scripts/run-antsibull-changelog.sh
```

### "Version must be higher than current version"

Check current version:

```bash
grep version galaxy.yml
```

Ensure target version is higher: 1.0.1 > 1.0.0 ✓

### "No changelog fragments found"

Ensure fragments exist:

```bash
ls changelogs/fragments/*.yml
```

At least one non-.keep fragment must exist.

### "antsibull-changelog fails"

Verify changelogs/config.yaml exists:

```bash
cat changelogs/config.yaml
```

Validate fragment YAML syntax:

```bash
yamllint changelogs/fragments/*.yml
```

## Script Files

This skill includes scripts in `scripts/`:

- `run-antsibull-changelog.sh` - Wrapper for antsibull-changelog with blocking IO fix
- `generate-release-summary.py` - Auto-generate release summary with proper backticks
- `update-galaxy-version.py` - Update galaxy.yml version field

All scripts support virtual environment activation and include dependency checks.

## Integration

This skill integrates with:

- `release-analyze` - Analyzes pending releases (run before this)
- `docs-generate` - Generates documentation (run after this)
- `lint` - Runs linters (run after this)
- `sanity` - Runs sanity tests (run after this)

## Exit Codes

- `0`: Release prep successful
- `1`: Preparation failed (git errors, validation failures)
- `2`: Invalid parameters or configuration

## Output Format

Present each step as a numbered section:

1. What the step does
2. The command(s) to run
3. What to verify before proceeding

Show final status with:

- ✅ Branch created: `prep_vVERSION`
- ✅ galaxy.yml updated: `CURRENT_VERSION` → `VERSION`
- ✅ Release summary created
- ✅ CHANGELOG generated
- ✅ (amazon.aws/community.aws only) AMAZON_AWS_COLLECTION_VERSION updated
- ✅ (kubernetes.core/community.okd only) Makefile VERSION and README.md version updated

List changed files and provide clear next steps.
