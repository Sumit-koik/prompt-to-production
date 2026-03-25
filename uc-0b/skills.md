# skills.md
# INSTRUCTIONS: Generate a draft by prompting AI, then manually refine this file.
# Delete these comments before committing.

skills:
  - name: verify_clause_completeness
    description: Ensure every numbered clause in the original text is explicitly addressed.
    input: text (source document), text (output draft)
    output: boolean (true if all numbered clauses are present)
    error_handling: Fail validation and list missing clauses if any are omitted.

  - name: [second_skill_name]
    description: [One sentence]
    input: [Type and format]
    output: [Type and format]
    error_handling: [What does it do when input is invalid or ambiguous?]
