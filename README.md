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

The bundled skill matches the [reviewed Hermes Rubric source](https://github.com/hermes-labs-ai/hermes-rubric/blob/5e790b06293d484cd5d7d226fd4311ff23f0f9c1/skills/hermes-rubric/SKILL.md).
