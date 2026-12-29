# Inbox Triage

Draft a support reply in your own words, see what needs checking and turn edits you like into rules you can use again.

**[Download Inbox Triage v1.0.0 (ZIP)](https://github.com/skyremote/inbox-triage-skill/releases/download/v1.0.0/inbox-triage_v1.zip)** · [Read the skill](./SKILL.md) · [View the release](https://github.com/skyremote/inbox-triage-skill/releases/tag/v1.0.0)

## Try two fictional emails

1. Unzip the download, open `inbox-triage/SKILL.md` in a text editor and paste the contents into a new AI chat. You can also copy the [plain text](https://raw.githubusercontent.com/skyremote/inbox-triage-skill/v1.0.0/SKILL.md) directly.
2. Add the following request and send it in the same chat.

> Run the demo. Show me what you’d write to Sam and what I need to check for the other customer.

3. Check how it handles both cases.

| Customer message | What to look for |
| --- | --- |
| Sam wants another copy of an invoice. | The draft greets Sam by name and asks which month. It leaves out any claim that a file is attached. |
| A customer reports a duplicate charge. | The assistant flags the payment check for you and avoids promising a refund. |

## Teach it one preference

Change the wording of a draft, then ask for one rule you could apply to the next customer. For example, “Hi there” becoming “Hi Alex” could mean “Use the first name when the sender has clearly given it.” See whether the next reply says “Hi Sam”.

Keep the rules you agree with and paste them into a new chat when you need them. Leave customer details out.

## Using your own examples

Provide an anonymised request, facts you can confirm and a couple of replies you like. Use only material you have permission to share. Review every draft before you send it.

The ZIP contains three text files. [SKILL.md](./SKILL.md) contains the instructions and fictional examples, [agents/openai.yaml](./agents/openai.yaml) supplies display settings, and [LICENSE](./LICENSE) covers reuse. No scripts, API keys or inbox connection are required.

Created by [NavAIgate](https://www.navaigate.dev) · [MIT licence](./LICENSE)
