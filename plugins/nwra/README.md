# Northwest Registered Agent for Claude Code

Form and manage your business from Claude Code through your [Northwest Registered Agent](https://www.northwestregisteredagent.com) account: business formation, registered agent service, annual reports and other state filings, compliance deadlines, documents and mail, plus a business domain, email, and phone number.

## Install

In Claude Code:

```
/plugin marketplace add Northwest-Registered-Agent/nwra-claude-plugin
/plugin install nwra@nwra-plugins
```

If the install fails with an "invalid manifest" error, update Claude Code (`claude update`) and try again.

## Setup

After installing, run `/mcp`, select `plugin:nwra:nwra`, and sign in with your Northwest account in the browser window that opens.

## Usage

Ask in plain language, for example "when is my Oregon annual report due?" or "set up email for my new domain", or use the commands:

| Command | What it does |
| --- | --- |
| `/nwra:status` | Overview of your companies, open orders, and anything needing attention |
| `/nwra:form-business [name] [state] [type]` | Start forming an LLC, corporation, or other entity |
| `/nwra:filings [company]` | Upcoming and overdue state filings and compliance deadlines |
| `/nwra:setup-identity [company or domain]` | Set up a business domain, email, and phone number |

Claude always shows you a summary, including any cost, and waits for your confirmation before submitting a filing, placing an order, or changing live settings such as DNS.

## Examples

- "When is my Oregon annual report due, and is my company in good standing?"
- "Form an LLC called Cedar Ridge Consulting in Washington."
- "Did Northwest receive any documents for my company this month? Summarize anything with a deadline."
- "Find an available domain for Cedar Ridge Consulting and set up business email on it."
- "Forward my business phone number to my cell phone."

## Troubleshooting

| Problem | What to do |
| --- | --- |
| Install fails with "invalid manifest" | Update Claude Code (`claude update`) and install again. |
| Claude says the Northwest tools aren't available, or asks you to sign in | Run `/mcp`, select `plugin:nwra:nwra`, and sign in (or authenticate again if your session expired). |
| `/nwra:` commands don't appear | Run `/plugin` and check that `nwra` is installed and enabled, then restart Claude Code. |
| A company or order is missing | The plugin only sees the Northwest account you signed in with. Check you used the right account; to switch, clear the authentication in `/mcp` and sign in again. |
| Something else | Contact [Northwest support](https://www.northwestregisteredagent.com/contact-us) or [open an issue](https://github.com/Northwest-Registered-Agent/nwra-claude-plugin/issues). |

## Privacy

See the [Northwest Registered Agent privacy policy](https://www.northwestregisteredagent.com/privacy-policy).
