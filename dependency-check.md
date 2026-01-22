# Dependency Check Command

Analyze dependencies for security vulnerabilities and outdated packages.

## Check For

- Outdated packages with available updates
- Known security vulnerabilities (CVEs)
- Deprecated packages
- License compatibility issues
- Unused dependencies
- Breaking changes in available updates
- Transitive dependency vulnerabilities

## Analysis Process

1. Read package.json / requirements.txt / go.mod / Cargo.toml
2. Identify current versions
3. Check for latest stable versions
4. Flag security vulnerabilities with CVE numbers
5. Note breaking changes in upgrades
6. Identify deprecated packages
7. Flag unused dependencies

## Output Format

For each package:

- **Current version** vs **Latest version**
- **Security status:** Any known CVEs
- **Update recommendation:** Safe to update? Breaking changes?
- **Migration notes:** What changes needed for major version bumps
- **Priority level:** Critical/High/Medium/Low

**Target:** $ARGUMENTS (package.json, requirements.txt, etc.)

Provide specific version numbers and upgrade commands.
