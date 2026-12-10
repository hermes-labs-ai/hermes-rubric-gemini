# Hermes Rubric for Gemini CLI

Use Gemini CLI to load the Hermes Rubric skill for assessing agent outputs, documents, and application runs against cited evidence. The skill explains how to inspect coverage and choose a feedback policy.

```sh
gemini extensions install https://github.com/hermes-labs-ai/hermes-rubric-gemini
```

Run `gemini extensions list` to confirm that `hermes-rubric` appears under Agent skills. For a first task, ask Gemini to use the skill to assess a local Markdown file against a criterion you provide.

Running an assessment requires the separate `hermes-rubric` Python package and a supported assessment backend. The extension bundles the skill only. See the [package installation instructions](https://github.com/hermes-labs-ai/hermes-rubric/tree/v1.2.3#install) for setup.

The bundled skill comes from [Hermes Rubric v1.2.3](https://github.com/hermes-labs-ai/hermes-rubric/blob/78e7848b0249c32a7ad8a4269d3e9e98f780581e/skills/hermes-rubric/SKILL.md).
