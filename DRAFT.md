# Contact form and privacy page

Adds a "Get in touch" form near the bottom of the page, a Contact link in the menu,
and a privacy page. Also removes the "Stay in the loop" email signup, with its menu link
and "Get Notified" button. The Instagram button stays.

## Still to do

**Review the wording**

- [ ] Check the privacy page, especially the promises about messages (waiting on
  Yvonne)
- [ ] Remove the "Email updates" part of the privacy page and the mention of the email
  list, now that the signup is gone (waiting on Yvonne's OK)

**Connect the form**

- [x] Sign up at formspree.io with the email address where Yvonne wants to get
  messages. Don't give the password to Claude or put it in this file.
- [x] Check that Formspree shows that address as confirmed.
- [x] Create a new form called "Website contact form", sent to that address.
- [x] Copy the form's address, which looks like `https://formspree.io/f/abcdwxyz`, and
  give it to Claude.
- [x] Claude puts it in the draft in place of the `YOUR_FORM_ID` address.
- [x] Claude sends one test message from the preview, after getting a yes.
- [x] Check that the message arrives (look in spam too) and that the thank-you message
  appears on our own page. If Formspree shows a CAPTCHA page or an error, turn off
  reCAPTCHA in the form's settings and try again.

## After it's live

This file is deleted when the draft is published, so Claude should go through this
step with the user at that point:

- [ ] In the form's settings, restrict it to `yvonnerogalski.com`, then check that it
  still sends from the live site.
