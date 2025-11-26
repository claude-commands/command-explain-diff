---
argument-hint: "<ref1>..<ref2> | <file>"
description: "Explain changes between commits, branches, or files"
model: claude-opus-4-5-20251101
allowed-tools: ["Bash", "Read", "Glob", "Grep"]
---

**If `$ARGUMENTS` is empty or not provided:**

Explain recent changes in the repository.

**Usage:** `/explain-diff <ref1>..<ref2> | <file>`

**Examples:**

- `/explain-diff` - Explain uncommitted changes
- `/explain-diff HEAD~3..HEAD` - Explain last 3 commits
- `/explain-diff main..feature` - Explain branch differences
- `/explain-diff abc123..def456` - Explain between commits
- `/explain-diff src/api/users.ts` - Explain changes to specific file

**Workflow:**

1. Get diff between references
2. Parse and categorize changes
3. Explain purpose of each change
4. Summarize overall impact
5. Highlight potential issues

Proceed with explaining uncommitted changes.

---

**If `$ARGUMENTS` is provided:**

Explain the specified diff.

## Configuration

Parse arguments:

- **Range**: `ref1..ref2` or `ref1...ref2`
- **File**: Specific file path
- **Commit**: Single commit SHA
- **--stat**: Include statistics
- **--context**: Lines of context (default: 3)

## Steps

### 1. Determine Diff Type

```bash
# Check if it's a range
echo "$ARGUMENTS" | grep -E "\.{2,3}"

# Check if it's a file
test -f "$ARGUMENTS" && echo "file"

# Check if it's a commit
git rev-parse --verify "$ARGUMENTS" 2>/dev/null
```

### 2. Get Diff Content

**Uncommitted changes:**

```bash
git diff HEAD
git diff --staged
```

**Between refs:**

```bash
git diff <ref1>..<ref2>
```

**For a file:**

```bash
git diff HEAD -- <file>
git log -p -1 -- <file>
```

**Single commit:**

```bash
git show <commit>
```

### 3. Get Diff Statistics

```bash
# Summary stats
git diff <range> --stat

# Per-file changes
git diff <range> --numstat
```

### 4. Categorize Changes

Group by type:

| Category | Pattern |
| -------- | ------- |
| Feature | New functions, classes, files |
| Bug fix | Error handling, edge cases |
| Refactor | Renamed, restructured |
| Style | Formatting, whitespace |
| Docs | Comments, README |
| Test | Test files, assertions |
| Config | Package.json, configs |

### 5. Analyze Each Hunk

For each change hunk:

1. Identify the file and location
2. Understand the before/after state
3. Determine the purpose
4. Note any concerns

### 6. Generate Explanation

Example output for `main..feature-auth`:

```text
# Diff Explanation: main..feature-auth

## Summary

This branch adds user authentication with JWT tokens and session
management. It includes new API endpoints, middleware, and tests.

**Statistics:**

- Files changed: 12
- Insertions: +450
- Deletions: -23
- Commits: 5

## Changes by Category

### New Features (3 files)

**src/auth/login.ts** (+120 lines)

Added login endpoint that:

- Validates email and password
- Generates JWT token with 24h expiry
- Sets HTTP-only cookie for session
- Returns user profile on success

**src/auth/middleware.ts** (+85 lines)

Added authentication middleware that:

- Extracts JWT from Authorization header or cookie
- Verifies token signature and expiry
- Attaches user to request context
- Returns 401 for invalid/missing tokens

**src/auth/logout.ts** (+35 lines)

Added logout endpoint that:

- Clears session cookie
- Invalidates refresh token
- Returns success response

### Modified Files (4 files)

**src/app.ts** (+15 -3 lines)

Changes:

- Added auth routes to Express app
- Configured cookie-parser middleware
- Added CORS settings for credentials

Why: Required to wire up authentication endpoints

**src/types/express.d.ts** (+8 lines)

Changes:

- Extended Express Request type
- Added user property to request

Why: TypeScript support for authenticated requests

### Tests (3 files)

**tests/auth/login.test.ts** (+95 lines)

- Tests valid login with correct credentials
- Tests invalid email format
- Tests incorrect password
- Tests rate limiting

**tests/auth/middleware.test.ts** (+72 lines)

- Tests valid token acceptance
- Tests expired token rejection
- Tests missing token handling

### Configuration (2 files)

**package.json** (+3 -1 lines)

Added dependencies:

- jsonwebtoken@9.0.0
- cookie-parser@1.4.6

**.env.example** (+2 lines)

Added variables:

- JWT_SECRET
- JWT_EXPIRY

## Potential Issues

1. **Security**: JWT secret should be at least 256 bits
2. **Missing**: No refresh token rotation implemented
3. **TODO**: Rate limiting not yet connected

## Impact Assessment

- Breaking changes: None
- Migration needed: Add JWT_SECRET to environment
- Risk level: Medium (new auth system)
```

### 7. File-Specific Explanation

When explaining a single file:

```text
# Diff Explanation: src/api/users.ts

## Recent Changes

Last modified: 2024-01-15 by @developer
Commits affecting this file: 3

## Change Details

### Commit abc1234: "fix: handle null user gracefully"

Lines 45-52:

Before:

The function assumed user always exists and would throw
on null reference.

After:

Added null check with early return and appropriate error.

Why: Prevents crash when user not found in database.

### Commit def5678: "refactor: extract validation logic"

Lines 78-95:

Before:

Validation logic was inline in the handler, making it
hard to test and reuse.

After:

Extracted to separate validateUser function that:

- Checks required fields
- Validates email format
- Returns structured errors

Why: Improves testability and reusability.

## Overall Assessment

These changes improve error handling and code organization
without changing the API contract. Safe to deploy.
```

## Output Structure

```text
# Diff Explanation

## Summary
[High-level overview of changes]

## Statistics
[Files, lines, commits affected]

## Changes by Category
[Grouped and explained changes]

## Potential Issues
[Warnings or concerns]

## Impact Assessment
[Breaking changes, migrations, risk]
```

## Context Levels

| Level | Description |
| ----- | ----------- |
| Brief | One-line per file |
| Normal | Paragraph per major change |
| Detailed | Line-by-line explanation |

## Notes

- Large diffs may be summarized
- Binary files are noted but not explained
- Sensitive content (keys, passwords) is flagged
- Use `--stat` for overview first
