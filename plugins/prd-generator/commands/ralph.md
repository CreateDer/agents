Please convert the existing PRD: $ARGUMENTS by spawn prd-generator agent to convert PRD to Ralph's JSON format.

Follow these steps:

# PLAN
- Receive [$ARGUMENTS] a exiting PRDs from the user
- find existing [$ARGUMENTS] PRDs.
- Take a PRDs (markdown file or text)
- Understand the PRDs

# CONVERT
- spawn `prd-generator` agent to convert it to Ralph's JSON format.

## Output Format
```json
{
  "project": "[Project Name]",
  "branchName": "ralph/[feature-name-kebab-case]",
  "description": "[Feature description from PRD title/intro]",
  "userStories": [
    {
      "id": "US-001",
      "title": "[Story title]",
      "description": "As a [user], I want [feature] so that [benefit]",
      "acceptanceCriteria": [
        "Criterion 1",
        "Criterion 2",
        "Typecheck passes"
      ],
      "priority": 1,
      "passes": false,
      "notes": ""
    }
  ]
}
```
## Result
- save to `/ralph/prd.json` if exists create new one as `/ralph/prd[number].json` 

# IMPORTANT
- Do NOT start implementing. Just create the Ralph's JSON.
- Must follow the Ralph's JSON output format.
