# skills.md
# INSTRUCTIONS: Generate a draft by prompting AI, then manually refine this file.
# Delete these comments before committing.

skills:
  - name: enforce_single_source_attribution
    description: Validates that each data point or claim maps to exactly one source document.
    input: string (claim), list (sources)
    output: boolean (true if claim comes strictly from one source document)
    error_handling: Flag claim with NEEDS_REVIEW if it blends multiple sources.

  - name: [second_skill_name]
    description: [One sentence]
    input: [Type and format]
    output: [Type and format]
    error_handling: [What does it do when input is invalid or ambiguous?]
