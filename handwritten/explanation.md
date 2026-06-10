# Handwritten Explanation: SQL Precedence Bug in Task Search

## Bug Location
- **File:** backend/src/main/java/com/internal/tasktracker/TaskRepository.java
- **Lines:** 14-16 (native SQL query)

## How I Found It

1. Started with grep search for TODO, FIXME, BUG comments — no obvious markers
2. Manual code inspection of the repository layer
3. Read the SQL query carefully and identified the precedence issue:
   - Original query: `WHERE archived = FALSE AND LOWER(title) LIKE :term OR LOWER(description) LIKE :term AND ...`
   - The OR operator was not grouped with the title/description conditions
4. This became the highest-value target for fixing

## Root Cause

SQL operator precedence (AND > OR) meant the WHERE clause was evaluated as:
```
(archived = FALSE AND title_matches) OR (description_matches AND status_matches)
```

So an archived task would be included if:
- Its description matched the search term, AND
- The status filter was satisfied

This violated the "always exclude archived" requirement.

## Fix Applied

Added parentheses around the search conditions to enforce correct grouping:
```sql
WHERE archived = FALSE AND (LOWER(title) LIKE :term OR LOWER(description) LIKE :term) AND (:status IS NULL OR status = :status)
```

Now it evaluates as:
```
archived = FALSE AND (title_matches OR description_matches) AND (status_filter_ok)
```

Archived tasks are always excluded first, then search and status filters apply.

## Verification

Created a regression test that:
1. Inserted an archived task with description "api"
2. Inserted a visible task with description "api"
3. Searched for "%api%"
4. Expected 1 result (the visible one only)

**Before fix:** Test returned 2 results (bug confirmed)
**After fix:** Test returned 1 result ✓

## Why This Matters

This bug silently corrupts search results when:
- User searches for something in task descriptions
- AND applies a status filter at the same time
- AND there are archived tasks with matching descriptions

The impact is low visibility (requires specific query pattern) but high severity (data correctness).

