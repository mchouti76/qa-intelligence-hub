# Delta-Aware PR Reviewer Prompt

## Objective
Analyze the provided Git Delta (diff) against the **Enterprise Testing Policy**.

## Input Data
- **Delta:** {{GIT_DIFF}}
- **Context:** {{WORKSPACE_SUMMARY}}

## Review Criteria
1. **Regression Risk:** Does the delta modify any existing Page Object Models (POM) in a way that breaks legacy tests?
2. **Policy Compliance:** - Are new elements using `getByTestId`? 
   - Is there any `await page.waitForTimeout()` introduced in this diff?
3. **Logic Gaps:** Based on the changes in the `.ts` files, what new test scenarios are missing?

## Output Format
Provide a summary of "Critical Findings" followed by a list of "Missing Test Scenarios" specific to this delta.
