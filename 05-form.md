# 5. "Create New Agent" Form (Forms, Formspree, Text Decoration)

- The form must include various input types: `Text`, `Email`, `Number`, `Select` (for language model selection), `Checkboxes`, and `Radio` buttons.
- **Server Integration:** The form will be connected to the Formspree service (`action="..." method="POST"`) to allow actual data submission.
- **Visual User Feedback:** Use form state selectors (`:valid`, `:invalid`, `:focus`, `:placeholder-shown`) to display a red border for invalid fields and a green border for valid fields.
