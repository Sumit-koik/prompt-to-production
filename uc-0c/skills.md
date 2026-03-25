# skills.md
# INSTRUCTIONS: Generate a draft by prompting AI, then manually refine this file.
# Delete these comments before committing.

skills:
  - name: aggregate_by_ward_and_category
    description: Aggregates records strictly by ward and category without silently blending other scopes.
    input: list of records
    output: aggregated records mapped by ward and category
    error_handling: Fail and return error if records lack ward or category fields.

  - name: [second_skill_name]
    description: [One sentence]
    input: [Type and format]
    output: [Type and format]
    error_handling: [What does it do when input is invalid or ambiguous?]
