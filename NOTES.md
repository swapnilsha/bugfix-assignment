# NOTES

## Summary of Changes
- Removed the artificial delay (`Thread.sleep`) from the task search API.
- Added validation for invalid task status values and returned HTTP 400 instead of a server error.
- Added validation for invalid page and pageSize values.
- Fixed SQL query precedence by grouping the title and description search conditions correctly.
- Improved frontend pagination by resetting to page 1 when search or status filter changes.
- Fixed frontend loading and error state handling.

## What I Chose Not to Change
- I did not refactor the overall project structure or replace existing logging statements because they were outside the scope of the assignment and did not affect functionality.

## Biggest Remaining Risk
- The application performs pagination in memory after fetching all matching records, which may not scale efficiently for a very large dataset.

## AI Usage
- I used ChatGPT to review the code, identify potential bugs, and verify the fixes. I implemented, tested, and validated all final changes myself.