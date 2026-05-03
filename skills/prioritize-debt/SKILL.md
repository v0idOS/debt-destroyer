# Prioritize Technical Debt

## Objective
Evaluate the existing `DEBT_MAP.md` (or scan for debt if it doesn't exist) and prioritize items based on the risk they pose to upcoming feature development.

## Instructions
1. Read the `DEBT_MAP.md` file in the current directory. If it doesn't exist, execute the steps of `/map-debt` first.
2. For each item in the debt map, estimate:
   - **Impact**: How much does this debt slow down development or increase bug risk? (High/Medium/Low)
   - **Effort**: How hard is it to fix? (High/Medium/Low)
3. Generate a prioritized list where "High Impact, Low Effort" items are at the top (Quick Wins), followed by "High Impact, High Effort" (Strategic Refactoring).
4. Present this prioritized list to the user and clearly isolate the top 1-2 items that must be resolved before they implement their next feature.

## Constraints
* Focus heavily on items that will block or complicate the user's immediate feature roadmap.
