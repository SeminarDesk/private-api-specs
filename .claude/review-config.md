---
tooling:
  validate: "npm run -s validate"
  lint: "npm run -s lint"

tooling-severity:
  validate: "blocker"
  lint: "important"

risk-paths:
  high:
    - "private-api.json"

axes:
  - name: "api-compatibility"
    paths: ["private-api.json"]
    description: |
      Integrators build against this spec; once an operation is on `main` it is released.
      Breaking for a released operation: removing or renaming a path, parameter, property or
      enum value; a new required request property or parameter; a stricter request rule
      (shorter maxLength, narrower pattern or enum); a changed type or format; a changed
      status code or error body for the same condition; a response property that becomes
      optional or nullable. Enums in this spec are closed, so a new value in a response enum
      breaks clients that switch on it exhaustively: report it, the owner decides.
      Additive changes (new operation, new optional request property, new response property)
      are not breaking. The patch shows the lines a change removes or
      alters: a removed, renamed, retyped or tightened element there is the break to report,
      unless the requirements summary says the operation is not released yet.
    mode: "actionable"
    severity-bias: "important"
    references:
      - kind: "url"
        path: "https://google.aip.dev/180"
      - kind: "url"
        path: "https://opensource.zalando.com/restful-api-guidelines/#compatibility"

  - name: "house-conventions"
    paths: ["private-api.json"]
    description: |
      A new or changed operation follows the operations of the same kind already in this
      spec; cite the precedent. Status codes, error bodies, the 401/403/500/501 responses,
      list shape (`BaseList` plus `page`), `filter[...]` as deepObject, nullable references
      as `nullable` plus `allOf`, operationId and tag naming. A deviation from the precedent
      is a finding unless the owner's decision is quoted. Conventions are in CLAUDE.md.
    mode: "actionable"
    severity-bias: "important"
    references:
      - kind: "doc"
        path: "CLAUDE.md"

  - name: "backend-truth"
    paths: ["private-api.json"]
    description: |
      Every statement about behaviour (status code and when it occurs, validation rule,
      default, filter semantics, enum values, what a field contains) matches the backend in
      ../seminardesk-backoffice: controllers SemOrg/Controllers/PrivateApi*Controller.vb,
      services and data managers SeminarDeskBase/PrivateApi/, SQL in Database/dbo/. Cite the
      line that backs a claim; a claim for an endpoint not built yet is checked against the
      implementation task named in the commit. Enum values and terms shown to users take the
      English UI label from SeminarDeskBase/Resources/*.resx (the neutral, English file).
    mode: "actionable"
    severity-bias: "important"

invariants:
  - id: "next-is-unreleased"
    text: "Work for an unreleased change is committed to `next`. `main` changes only through a release sync from `next`."
  - id: "breaking-needs-decision"
    text: "A breaking change to an operation that exists on `main` ships only with the owner's decision quoted in the task or its comments."
---

# Private API spec: review config

The file under review is a contract, not code. Integrators read the descriptions as promises, so
a description that contradicts the schema, another description or the backend is a defect, not a
style point. Read the whole changed operation, not only the changed lines.

Spectral (`npm run lint`) fails on errors only. Its warnings about missing operation
descriptions and unused components describe the existing spec and are not findings.

`npm run lint` uses the Spectral version pinned in `.tool-versions`, run through mise. Where
mise or the pinned tool is missing, report it as a Required Verification (`mise install` in the
repository root), never as a pass.
