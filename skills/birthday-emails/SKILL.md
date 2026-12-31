---
name: birthday-emails
description: Preview or send birthday and work anniversary emails to colleagues with EveryMoment Event Mailer. Use when someone asks who gets a greeting email today, or wants to send birthday wishes to the team by email.
---

# Birthday and work anniversary emails

Needs the EveryMoment Event Mailer connector. If its tools are missing or ask for sign-in, tell the user to connect it.

Dates are in India time, as `YYYY-MM-DD`. Emails can be sent for today or an earlier day, not a future one.

## Steps

1. **Preview.** Call `preview_occasion_emails` for the day.
2. **Show it.** Separate personal greetings from team announcements. Give the names, how many people would get each announcement, and how many already have it.
3. **Check the sender.** Call `check_connections`. If the sender is not verified, use the mailer-setup skill and stop here.
4. **Ask.** State the number of people and which emails will go out. Say that sent emails cannot be taken back. Wait for a clear yes.
5. **Send.** Call `send_occasion_emails` with `confirm: true`. Set `parts` to `personal`, `announcements` or `all`, exactly as approved.
6. **Report.** Say how many were sent, skipped and failed, with the reason for each failure.

A yes covers one day and one set of emails. Preview and ask again for another day. If the preview shows nothing due, say so and send nothing.
