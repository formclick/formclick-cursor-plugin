---
name: add-website-form
description: Add a working contact, signup or enquiry form to a website or app, or connect an existing HTML form that has no backend, using a Formclick HTML form. Use when the user wants form submissions from their own site emailed to them or saved.
---

# Add a form to a website

1. **Look first.** Find the page or component where the form belongs, the framework, the styling method and any existing form. Keep an existing form's fields and design.
2. **Agree the details.** You need the fields and the email address for notifications. If no address is given, Formclick uses the account's email. Ask only about what you cannot work out.
3. **Reuse or create.** Check `list_forms` with type `html_form` in case the form already exists. Otherwise create it with `create_html_form`. If the tools are missing, ask the user to connect Formclick; creating a form needs full access.
4. **Get the code** with `get_embed_code`, passing the form's fields. Use the endpoint and access key exactly as returned. Never invent either.
5. **Add it to the project** in the project's own style:
   - Every input has a `name` and a visible label. Email fields use `type="email"`.
   - Static pages: a normal form post works without JavaScript.
   - React, Vue and similar: send JSON with `fetch`, disable the button while sending, and show clear success and error messages. Keep what the visitor typed if sending fails.
   - Keep the honeypot field if the returned code has one.
6. **Check it.** Run the project's type check or build. Offer to send one test submission. It creates a real entry and may send an email, so wait for a yes. Then confirm that it arrived with `list_submissions`.

## Good to know

- The access key belongs in the page. It can only submit to that form, so it does not need to be hidden.
- File uploads, captcha and domain limits depend on the user's plan. Check before promising them.
- If the site has a Content Security Policy, it must allow the Formclick endpoint in `form-action` for normal posts, or `connect-src` for `fetch`.
