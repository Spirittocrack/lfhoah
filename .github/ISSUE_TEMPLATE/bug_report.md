name: Bug report
description: Report a reproducible bug or unexpected behavior
labels: ["bug"]
body:
  - type: markdown
    attributes:
      value: |
        Thanks for taking the time to report an issue. Please fill in as much
        detail as possible. **Do not paste session IDs, UIDs, or credentials.**
  - type: input
    id: version
    attributes:
      label: Version / commit
      description: Which version of `pocket-trader` (or the git commit) are you on?
      placeholder: "2.0.0, or the commit hash"
    validations:
      required: true
  - type: dropdown
    id: environment
    attributes:
      label: Environment
      description: Python version and OS
      options:
        - Python 3.9 / Windows
        - Python 3.9 / macOS
        - Python 3.9 / Linux
        - Python 3.10+ / Windows
        - Python 3.10+ / macOS
        - Python 3.10+ / Linux
        - Other
    validations:
      required: true
  - type: textarea
    id: steps
    attributes:
      label: Steps to reproduce
      description: Minimal code and the exact steps that trigger the problem
      placeholder: |
        1. Connect to the demo region
        2. Authenticate via `emit.auth(...)`
        3. Subscribe to an asset
        4. See the traceback below
    validations:
      required: true
  - type: textarea
    id: expected
    attributes:
      label: Expected behavior
      description: What did you expect to happen?
    validations:
      required: true
  - type: textarea
    id: actual
    attributes:
      label: Actual behavior
      description: What actually happened? Include tracebacks and error messages.
    validations:
      required: true
  - type: textarea
    id: context
    attributes:
      label: Additional context
      description: Logs, async event timing, network conditions, or anything else relevant.