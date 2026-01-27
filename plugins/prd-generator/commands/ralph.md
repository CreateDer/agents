Please convert the existing PRD: $ARGUMENTS by spawn prd-generator agent to convert PRD to Ralph's JSON format.

Follow these steps:

# PLAN
- find existing [$ARGUMENTS] PRD.
- Take a PRD (markdown file or text)


# CONVERT
- spawn `prd-generator` agent to convert it to Ralph's JSON format in your ralph directory.


# Output
## Format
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
save to `/ralph/prd.json` if exists create new one as `/ralph/prd[number].json` 

# IMPORTANT
- Do NOT start implementing. Just create the Ralph's JSON.
