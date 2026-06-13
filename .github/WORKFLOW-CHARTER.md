# Workflow Charter

## Overview
This document defines the workflow rules, validation gates, release practices, and rollback strategies for the repository. It ensures consistency, code quality, and safe deployments.

---

## Validation Gates

All Pull Requests must pass the following checks before merging into `main`.

### 1. Build Check
- **What it checks:** Ensures the project builds successfully
- **Failure means:** Code is not in a runnable state
- **Config location:** `.github/workflows/build.yml`

### 2. Test Suite
- **What it checks:** Runs all unit/integration tests
- **Failure means:** Code is functionally incorrect
- **Config location:** `.github/workflows/test.yml`

### 3. Lint Check
- **What it checks:** Ensures code follows style and quality standards
- **Failure means:** Code quality issues exist
- **Config location:** `.github/workflows/lint.yml`

### Rule:
No PR can be merged if any validation gate fails.  
**Bypassing validation gates is strictly prohibited, even under deadline pressure.**

---

## Release Practices

### Versioning
- Follow **Semantic Versioning**:  
  `MAJOR.MINOR.PATCH` (e.g., v1.2.0)

### Tagging a Release

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin v1.0.0


### Tagging a Release

 **When it applies:**  
  Used when a specific commit in a shared branch (like `main`) introduces a bug but the rest of the system is stable.

- **First command to run:**
```bash
git revert <commit-hash>