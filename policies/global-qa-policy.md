# Enterprise Testing Policy (2026)

## Asset Matching (Blockchain/PE/Bonds)
1. **Atomic Swaps:** Every DvP (Delivery vs Payment) flow must have a dual-sided verification.
2. **Finality Checks:** Tests must assert that transactions reached finality, not just mempool acceptance.
3. **Data Integrity:** No PII should ever be visible in test logs or screenshots.

## Playwright Standards
- Pattern: Page Object Model (POM).
- Locators: Priority to getByTestId > getByRole.
- Performance: Every test must include a 'Time to Finality' metric.
