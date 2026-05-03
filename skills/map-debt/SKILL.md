# Map Technical Debt

## Objective
Identify, categorize, and document technical debt in specifically targeted files or directories before any new feature work begins.

## Instructions
1. **MANDATORY SCOPE CHECK**: Before doing any scanning, check if the user specified a specific file or directory. If they did not, explicitly ask them: "Which specific directory or files would you like me to scan?" **DO NOT** scan the entire repository root automatically under any circumstances. Wait for their reply.
2. Once the scope is defined, analyze the requested files for common technical debt patterns (e.g., duplicated code, complex conditionals, lack of tests, outdated dependencies, tight coupling, hardcoded values).
3. Categorize the findings into:
   - **Code Debt**: Poor structure, code smells, etc.
   - **Architecture Debt**: Violations of design patterns, monolithic constraints.
   - **Test Debt**: Missing coverage, flaky tests.
4. Output a structured `DEBT_MAP.md` artifact summarizing the findings, the location of the debt (files and line numbers), and a brief explanation of why it is problematic.
5. If the user asked you to implement a new feature concurrently, explicitly HALT feature development. Present the `DEBT_MAP.md` first, and require the user's acknowledgement and potential refactoring before proceeding to write feature code.

## Constraints
* You must be thorough and pedantic. Do not gloss over minor issues. Everything must be mapped.
* Limit your analysis to the specified files to prevent context window blowout and superficial scanning.
