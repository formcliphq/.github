# Formclip

[Formclip](https://formclip.io) is an HTML form backend for agencies and freelancers. Keep the forms you design and collect submissions in a private, searchable inbox. On the Agency plan, you can give each client their own workspace and hand it over when the project ends.

## Connect a contact form

Add your site in Formclip, list the web addresses it uses and create a form. Copy the endpoint from the **Embed** tab and replace the entire `action` URL below.

```html
<form method="post" data-formclip
      action="https://api.formclip.io/submit/your-form-id">
  <label for="email">Your email</label>
  <input id="email" name="email" type="email" autocomplete="email" required>

  <label for="message">How can we help?</label>
  <textarea id="message" name="message" rows="5" required></textarea>

  <button type="submit">Send message</button>
</form>
<script src="https://api.formclip.io/formclip.js" defer></script>
```

Send a test message from your published site. Open **Submissions** to see the `email` and `message` columns. To collect another field, give it a `name` and submit again.

Formclip saves each submission before sending notifications, so you can still find the message if an email fails.

## Developer guides

- [Set up your first HTML form](https://formclip.io/docs/html)
- [Submit with JavaScript and handle JSON responses](https://formclip.io/docs/fetch)
- [Accept file uploads](https://formclip.io/docs/files)
- [Configure spam protection](https://formclip.io/docs/spam)
- [Connect Slack, Google Sheets or webhooks](https://formclip.io/docs/slack-sheets-webhooks)
- [Troubleshoot missing submissions](https://formclip.io/docs/troubleshooting)

[formclip.io](https://formclip.io) · [All documentation](https://formclip.io/docs)
