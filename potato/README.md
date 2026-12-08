# Potato

<img src="./assets/potato.png" width="96" height="96" alt="Potato, a smiling potato with a green sprout">

Potato uses Lauren Tan’s pstack workflows to help design, build, and verify changes. Try “Use architect to review this design” or “Use tdd to fix this regression.”

## Install in Request

Choose **Install bot → Connect GitHub repository**, select `GenerationSoftware/bee-bots`, use branch `main`, and enter `potato` as the plugin directory. Under **Customize name and description**, set the display name to **Potato**. The plugin ID is `potato`. After installation, select a bee under **Run on**.

The plugin requests no Request API scopes or integration bindings. Adapter-specific workflows use the tools available on the selected bee.

## Included skills

The [Potato entry skill](./skills/potato/SKILL.md) routes engineering tasks to [poteto-mode](./skills/poteto-mode/SKILL.md). The [pstack guide](./docs/guide/README.md) describes the workflows, and [poteto-help](./skills/poteto-help/SKILL.md) helps you choose one.

The 60 upstream skills, their scripts and references, the agent briefs, and the guides come from pstack v0.15.51 at commit `ecaecf2a4bcdf75d2e0ebfcd3a20dcdbcb2320a8`. The upstream files are distributed under Lauren Tan’s MIT license. [Pinned upstream source](https://github.com/cursor/plugins/tree/ecaecf2a4bcdf75d2e0ebfcd3a20dcdbcb2320a8/pstack) · [License](./LICENSE)
