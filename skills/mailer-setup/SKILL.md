---
name: mailer-setup
description: Connect LinkedIn, Instagram or an email sender to EveryMoment Event Mailer, or find out why posts or emails are not going out. Use when someone asks to set up the mailer, connect an account or verify an email domain.
---

# Event Mailer setup

Needs the EveryMoment Event Mailer connector.

## Steps

1. Call `check_connections` and show what is ready and what is missing.
2. Fix one thing at a time, starting with what the user needs first.

**LinkedIn or Instagram:** call `get_connect_link` and give the link. The user opens it while signed in to EveryMoment, logs in on that network's own page and allows access. If Instagram says app keys are missing, they are added first in Event Mailer, under Instagram Settings.

**Email sender:** adding a sender or its password is done on the Email Settings page in Event Mailer. To verify one, ask which address should get a test email and wait for a yes. Then call `verify_email_sender` with `confirm: true`. If SPF, DKIM or DMARC is missing, show each record the tool gives and explain that it is added where the domain's DNS is managed.

3. Call `check_connections` again and confirm the result.

Never ask for, accept or repeat a password, app key or login code in the chat. If the user pastes one, tell them not to use it here and to change it.

Report only what the tools return. Do not guess DNS values. DNS changes can take time to appear, so suggest checking again later if a record is still missing.
