# Formclick for Cursor

Add working forms to websites, create shareable forms, and review submissions with [Formclick](https://www.formclick.io), from Cursor.

You need a Formclick account. There is a free plan. You sign in through your browser, and there is no API key.

## What it adds

| Skill | Use it for |
|---|---|
| `add-website-form` | Add a contact or signup form to your site, or connect an HTML form that has no backend |
| `create-form` | Create a classic, chat or video form and get its link |
| `review-submissions` | Search and summarise the answers you received |

The agent uses these when your request matches, for example:

- "Add a contact form to this site and email me the submissions."
- "Create an event registration form with name, email and ticket type."
- "Summarise this week's answers to my Pricing enquiry form."

## What the agent can do in your account

With full access, the Formclick server's tools can:

- **Create and publish:** `create_form` makes a form and publishes it at a public link, unless you ask for a draft. `create_html_form` makes a form backend that accepts submissions from your website.
- **Change:** `update_form` can rename a form, publish it or take it offline, and change who gets notification emails, the redirect address and the success message.
- **Send data out:** `add_webhook` makes Formclick send every new submission of a form, including personal data in the answers, to the web address you give. Notification emails go to the addresses you set.
- **Remove:** `remove_webhook` deletes a webhook, so submissions stop going to that address.

The other tools only read: your account name and email, plan and usage, forms and their settings, embed code and submissions. No tool can delete forms or submissions, make payments or change who has access to your account. With read-only access, the agent cannot create, change, send or remove anything.

## What it runs, sends and fetches

- It connects to one service, the Formclick MCP server at `https://mcp.formclick.io/mcp`. That server works with your Formclick account.
- Sign-in happens at `app.formclick.io`. You choose read-only or full access.
- What you ask for, such as form names, questions and settings, is sent to Formclick. Forms and submissions you ask about are returned to Cursor.
- It has no scripts, hooks or background programs, and it collects no other data.
- The website skill edits files in your project when you ask for a form.

Remove access at any time in Formclick under **Settings → API & MCP**.

## Limits

The MCP server is in beta. It cannot delete forms or submissions, and it cannot change the questions in an existing form.

## Links

[Documentation](https://docs.formclick.io/mcp) · [Privacy](https://www.formclick.io/privacy) · [Terms](https://www.formclick.io/terms) · [Support](https://www.formclick.io/contact)

## License

MIT
