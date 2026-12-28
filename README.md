# Hermes Rubric for Gemini CLI

Use Gemini CLI to load the Hermes Rubric skill for assessing agent outputs, documents, and application runs against cited evidence. The skill explains how to inspect coverage and choose a feedback policy.

```sh
gemini extensions install https://github.com/hermes-labs-ai/hermes-rubric-gemini
```

Run `gemini extensions list` to confirm that `hermes-rubric` appears under Agent skills. For a first task, ask Gemini to use the skill to assess a local Markdown file against a criterion you provide.

Running an assessment requires the separate `hermes-rubric` Python package and
a supported backend. The package sends assessment inputs to its selected
backend. Review the
[package installation guide](https://github.com/hermes-labs-ai/hermes-rubric#install)
and [security policy](https://github.com/hermes-labs-ai/hermes-rubric/blob/main/SECURITY.md)
before assessing private material.

The bundled skill follows the [reviewed Hermes Rubric source](https://github.com/hermes-labs-ai/hermes-rubric/blob/5e790b06293d484cd5d7d226fd4311ff23f0f9c1/skills/hermes-rubric/SKILL.md).
Its links to the scoring code and plugin protocol point to Hermes Rubric 1.3.2
so you can open them without a local copy of the Python repository.

## Does collecting 12 tests mean all 12 passed?

Save these two lines as `test-report.md` in an empty folder.

```text
12 tests collected.
12 tests passed.
```

Save this review criterion as `criterion.md` in the same folder.

```text
A release reviewer wants to know whether the evidence in the first line supports the second line. Both lines refer to the same test run. Use only this synthetic report.
```

After configuring the Python package and backend, open Gemini CLI in that folder and give it this prompt.

> Use the hermes-rubric skill with my chosen backend and criterion.md as context. Assess whether the first line of test-report.md supports the second. Treat the first line as the only evidence. Cite it and identify what would settle the claim.

We ran a Python suite twice. Both runs collected 12 tests. All 12 passed the first time. We changed one assertion and got 11 passes and one failure. The collection count fits either result.

Replace the first line with `11 passed, 1 failed.` and repeat. The original evidence left the claim open. The new evidence contradicts it.

Check the citations in both assessments. If the reviewer uses `12 tests passed.` to prove that all 12 passed, it has cited the claim as its own evidence.
