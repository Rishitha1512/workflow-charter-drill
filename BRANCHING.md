# Branching Strategy

## 1. Branch Naming Convention

All branches must follow a clear and consistent naming pattern:

- feature/<feature-name>  
  Example: feature/user-authentication

- bugfix/<issue-name>  
  Example: bugfix/login-error

- hotfix/<critical-fix>  
  Example: hotfix/payment-crash

- release/<version>  
  Example: release/v1.0.0

- chore/<task-name>  
  Example: chore/update-dependencies

---

## 2. Protected Branches

### main (Protected)

**Rules:**
- No direct commits allowed
- Pull Request (PR) required for all changes
- Minimum 1 approval required before merge
- All validation checks (CI) must pass
- Branch must be up-to-date before merging

**Why:**
The main branch represents production-ready code. These protections prevent broken or unreviewed code from being deployed.

---

## 3. Branch Lifecycle

1. Create a branch from main:
   ```bash
   git checkout -b feature/your-feature-name