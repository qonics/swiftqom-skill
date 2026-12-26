# SwiftQom skills

Install this and your AI coding assistant knows how to build with [SwiftQom](https://swiftqom.io),
bulk SMS for businesses: the endpoints, the fields, the errors and the rules for a safe integration.
It stops guessing.

```bash
npx skills add qonics/swiftqom-skill
```

| Skill | What the assistant can do with it |
|---|---|
| [`swiftqom`](skills/swiftqom/SKILL.md) | Send single and bulk SMS, check delivery status, read the credit balance, verify signed delivery callbacks, and handle errors, including a Cloudflare 403 |

A skill is a folder with a `SKILL.md` file in the open [Agent Skills](https://agentskills.io) format.
It works in Claude Code and in the other assistants that read skills. The assistant reads the short
`SKILL.md` first and opens a file in `references/` only when the work needs it.

## Other ways to install

**For all your projects:** add `-g` to the command above.

**Claude Code, as a plugin:**

```
/plugin marketplace add qonics/swiftqom-skill
/plugin install swiftqom@qonics-swiftqom
```

**By hand:** copy the folder `skills/swiftqom` into `.claude/skills/` of your project, or into the
folder your assistant reads.

If you installed the `swiftqom` skill from `qonics/skills` before, this one takes its place. Remove a
plugin you installed from there, so that the assistant does not read two versions.

## Use

Ask for what you need in plain words. The assistant loads the skill by itself.

> Add SMS notifications to the order flow with SwiftQom. Send a message when an order ships.

> Our SwiftQom calls return a 403 with an HTML page from the production server. Find out why and fix
> it.

> Add an endpoint that receives SwiftQom delivery callbacks and marks the message as delivered.

Then check what it wrote before you ship it:

- Your API key appears nowhere in the code, only the name of the environment variable.
- `GET /sender_id`, which is free, works from the server that will send.
- A failed send is reported to you and is not retried in a loop.

## Problems

If an assistant using this skill writes something that does not match the product,
[open an issue](https://github.com/qonics/swiftqom-skill/issues) with the prompt you gave and what it
wrote. Leave out API keys, phone numbers and the text of messages.

For questions about SwiftQom itself, see [swiftqom.io/docs](https://swiftqom.io/docs).

## Changing the skill

For the Qonics team: take every fact from the code of the product, change the skill in the same
release as the product, raise the version in `SKILL.md` and `.claude-plugin/marketplace.json`, and
run `claude plugin validate .`.

## License

[MIT](LICENSE). The license covers the files in this repository, not SwiftQom or its API, which have
their own terms.
