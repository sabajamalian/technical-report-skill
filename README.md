# Technical Report Skill

Use this GitHub Copilot skill when a technical proposal, assessment, or implementation guide needs to help readers make a decision. It starts with how the work happens today, then connects the recommendation to the evidence, tradeoffs, and a worked example.

## Install

Choose one route. You don't need both.

**Copilot CLI plugin:** In a version of [GitHub Copilot CLI that supports direct plugin installs](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference#plugin-specification-for-install-command), run:

```shell
copilot plugin install sabajamalian/technical-report-skill
```

Copilot CLI has deprecated direct plugin installs. If your version no longer supports this command, use the standalone route below.

**Standalone skill:** From your project, with a version of the GitHub CLI that supports [`gh skill install`](https://cli.github.com/manual/gh_skill_install), run:

```shell
gh skill install sabajamalian/technical-report-skill technical-report
```

You can also copy the entire [`skills/technical-report/`](skills/technical-report/) folder to `.github/skills/technical-report/` in a project that supports that [Copilot skill location](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills). For another Agent Skills client, use its documented skill location. Keep `assets/` next to `SKILL.md` so the template links work.

## Use it

Ask Copilot to use the skill and give it the decision, audience, and evidence it should work from:

> Use the technical-report skill to draft a Markdown proposal for our release engineering leads. We approve staging deployments in chat and sometimes can't tell which build an approval covers. Compare keeping the chat process with moving approvals into the pipeline. Walk through one deployment from build to approval, and mark anything we'd need to verify in a pilot.

The [Markdown starter](skills/technical-report/assets/technical-report-template.md) works in a text-only client. Use the optional [Word template](skills/technical-report/assets/technical-report-template.dotx) to start a new document in Word with an at-a-glance cover, linked contents, and an optional landscape architecture page. Automatic Word output depends on your client. Neither installation route requires Word, a diagram editor, or a specific model.

[MIT license](LICENSE).
