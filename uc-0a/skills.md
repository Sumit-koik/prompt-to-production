# skills.md
# INSTRUCTIONS: Generate a draft by prompting AI, then manually refine this file.
# Delete these comments before committing.

skills:
  - name: detect_severity_triggers
    description: Detect severity keywords (injury, child, school, hospital) to escalate priority.
    input: string (description text)
    output: boolean (true if severity keywords detected)
    error_handling: Return false if input is missing or empty.

  - name: [second_skill_name]
    description: [One sentence]
    input: [Type and format]
    output: [Type and format]
    error_handling: [What does it do when input is invalid or ambiguous?]
