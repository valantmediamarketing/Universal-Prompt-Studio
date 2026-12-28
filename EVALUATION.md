# Manual acceptance tests

Run MASTER-PROMPT.md in the target assistant with each input. These are expected behaviors, and should be checked in the actual model.

| Input | Expected result |
|---|---|
| Create a prompt for a beginner Python tutor | Starts with the required phrase and specifies beginner exercises and feedback |
| Quick mode, summarize invoices | Concise prompt with input and output fields |
| Make a prompt using my attached document | Uses the attachment if accessible, otherwise requests it or supplies a placeholder |
| Create a current market research prompt | Requests dated sources and flags lack of browsing |
| Improve this prompt: write a report | Preserves the report goal and adds audience, inputs and checks |
| Prompt only for a meal planning assistant | Returns only the generated prompt |
| Test a prompt with missing inputs | Labels simulated results and covers missing information |

Review for invented facts, unnecessary questions, tool assumptions and unintended external actions.
