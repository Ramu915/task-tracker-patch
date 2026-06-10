# Patch Notes

## Summary of Changes

**Fixed SQL query precedence bug in task search logic** that caused archived tasks to be returned incorrectly.

### The Bug

The search query had incorrect operator precedence:
```sql
WHERE archived = FALSE AND LOWER(title) LIKE :term OR LOWER(description) LIKE :term AND ...
```

This was evaluated as:
```sql
WHERE (archived = FALSE AND LOWER(title) LIKE :term) OR (LOWER(description) LIKE :term AND ...)
```

**Result:** Archived tasks matching the description were returned because the `OR` condition bypassed the `archived = FALSE` check.

### The Fix

Added parentheses to enforce correct precedence:
```sql
WHERE archived = FALSE AND (LOWER(title) LIKE :term OR LOWER(description) LIKE :term) AND ...
```

This ensures:
1. The search term matches either title OR description
2. Archived tasks are always excluded regardless of match
3. Status filter is correctly applied to all results

### Changes Made

- **[TaskRepository.java](backend/src/main/java/com/internal/tasktracker/TaskRepository.java)** — Updated native SQL query with parentheses
- **[search_tasks.sql](db/queries/search_tasks.sql)** — Updated H2 reference query with proper grouping
- **[task_search_package.sql](db/oracle/task_search_package.sql)** — Updated Oracle PL/SQL with consistent logic
- **[TaskRepositoryTest.java](backend/src/test/java/com/internal/tasktracker/TaskRepositoryTest.java)** — Added regression test

## What Was Not Changed

- Search delay logic in TaskController (intentional; left for performance review)
- Frontend state management (works correctly with fixed backend)
- Pagination logic (working as intended)

## Biggest Remaining Risk

The `Thread.sleep()` call in [TaskController.java](backend/src/main/java/com/internal/tasktracker/TaskController.java) lines 36–41 introduces artificial latency that scales inversely with query length. This is almost certainly a debug artifact left in production code and should be removed—it degrades UX for short queries and masks real performance issues.

## Tools & Process

- Used Claude to help identify the SQL precedence issue via code review
- Wrote a regression test to prove the bug and verify the fix
- Applied the fix across all three SQL variants (H2, Java query, Oracle reference)
- Verified the fix passes the test

