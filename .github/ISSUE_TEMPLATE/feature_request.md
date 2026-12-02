name: Feature request
description: Suggest an enhancement or new capability
labels: ["enhancement"]
body:
  - type: markdown
    attributes:
      value: |
        Thank you for suggesting an improvement. This project is unofficial,
        educational tooling — feature ideas should respect the platform's terms
        of service and never promise guaranteed profits.
  - type: textarea
    id: problem
    attributes:
      label: Problem
      description: What are you trying to do, and what makes the current API painful?
    validations:
      required: true
  - type: textarea
    id: proposal
    attributes:
      label: Proposed solution
      description: Describe the API shape or behavior you would like to see.
    validations:
      required: true
  - type: textarea
    id: alternatives
    attributes:
      label: Alternatives considered
      description: Workarounds or designs you have already considered.
  - type: textarea
    id: notes
    attributes:
      label: Notes
      description: Related docs, protocol research, or links if applicable.