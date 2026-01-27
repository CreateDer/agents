Please analyze the feature description: $ARGUMENTS then spawn prd-generator agent to create PRD.

Follow these steps:

# PLAN
- Receive [$ARGUMENTS] a feature description from the user
- Understand the problem described in the feature description [$ARGUMENTS]
- Ask essential clarifying questions (with lettered options)


# CREATE
- Generate a structured PRD based on answers
- Solve the issue in small, manageable steps, according to your plan
- Commit your changes after each step

# RESULT
- Save to `specs/prd-[feature-name].md`

# IMPORTANT
- Do NOT start implementing. Just create the PRD.
