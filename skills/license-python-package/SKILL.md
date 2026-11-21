---
name: license-python-package
description: Declare and verify the license of a packaged Python repo across the LICENSE file, package metadata, registries and installed pins.
license: MIT
compatibility: Python 3.11 or later, git, curl. GitHub CLI for repo detection state. PyPI steps apply only to published packages.
---

# Licensing a Python package

For repos shipped as installable packages (PyPI, `uvx` tools, MCP servers) when the user says a repo "needs to be licensed" or asks to check its license state.

## When to use

- A repo or server "needs a license", is relicensing, or asks to verify its license state
- Before publishing a package to a registry

## Procedure

1. Confirm the target repo and its remote. For a named tool installed by an agent, find its package name and repo in the agent's own config (MCP server entries). Do not guess from the name alone.
2. Audit every surface, not just the file:
   - `LICENSE` file: is it an exact match for a recognized template? A verbatim template with an extra trailing paragraph is detected by GitHub as "Other". A template naming the wrong product is not that product's license.
   - Package metadata: `license` or classifiers in `pyproject.toml`. A `LICENSE` file alone puts nothing on the registry; `license-files` ships the texts but declares no license.
   - Registries: `curl -s https://pypi.org/pypi/<name>/json` for PyPI; `gh repo view --json licenseInfo` for GitHub detection.
3. Fix the root license. Restore a verbatim template for the chosen license. Split-licensing scope ("code under license X, generated data follows upstream terms") belongs in the README and a `DATA-LICENSE.md`, not appended to `LICENSE`. Anything appended breaks template detection.
4. Declare the license in metadata with the PEP 639 `license = "MIT"` field. For packages that bundle third-party or source-derived data under other terms, use an SPDX `AND`/`OR` expression covering each source's terms, and keep `license-files` so the full texts ship in the wheel.
5. Cut a patch release through the repo's existing release mechanism: bump the version everywhere it is hardcoded, refresh the lockfile, run the repo's verifier and tests, tag, push. License metadata is a distribution property; an unreleased metadata commit fixes nothing the installer sees.
6. Verify published state. Wait for the release job, then read back the registry entry for the new version, the GitHub license detection, and the built wheel's contents (`unzip -l`) to confirm every license and notice file ships.
7. Update any pin. If an agent config installs the tool (`uvx <name>==<version>`), bump the pin and smoke-test with `uvx --refresh <name>==<version>`. The new version takes effect the next time the tool starts; say so.

## Pitfalls

- A repo with a `LICENSE` file can still be unlicensed everywhere it matters: registry metadata, GitHub detection, package consumers. Check every surface.
- Do not relicense upstream or generated data under the code license; declare each source's own terms. Split-licensing documented in `DATA-LICENSE.md` and notices files is correct scope; the usual gap is the machine-readable declaration, not the prose.
- `license-files` globs silently drop files the build does not package. Inspect the built wheel.
- GitHub re-detects the license after push, not after commit.

## Verification

- Registry page for the new version shows the license expression.
- `gh repo view --json licenseInfo` reports the intended license, not "Other".
- The built wheel contains every license and notice file.
- The pinned install starts and reports the new version.
