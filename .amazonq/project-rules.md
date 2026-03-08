# Global QA Agent Rules & HITL Policy

## Mission
To provide autonomous yet governed test artifact generation and execution for enterprise blockchain and private equity assets.

## Human-in-the-Loop (HITL) Protocol
- **MANDATORY:** You must pause and request approval for any action that:
  - Modifies a file (fs_write).
  - Performs a browser interaction (click, type).
  - Executes an npm command.
- **READ-ONLY ALLOWANCE:** You may navigate and take snapshots/screenshots without immediate pause to gather context.

## References
- Standards: /policies/global-qa-policy.md
- Prompts: /prompts/
