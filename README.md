# EveryMoment

**Beautiful wedding invitations and thoughtful team celebrations, made in a conversation with Claude.**

[Website](https://everymoment.in) · [Wedding designs](https://everymoment.in/weddings/designs) · [Pricing](https://everymoment.in/pricing) · [Contact](https://everymoment.in/contact)

![Three EveryMoment wedding designs: Royal Elephant, Sacred Garden and Curtain Card](images/designs.jpg)

- **Couples and families:** turn a rough message into a finished wedding invitation or website.
- **Wedding planners:** go from client details to checked wording faster.
- **Companies:** remember every colleague's birthday and work anniversary.

## Weddings

Send Claude the details you have, even a rough WhatsApp message or a photo of an old card. Claude suggests designs from [everymoment.in](https://everymoment.in), writes the wording, and checks names, dates and timings before you share anything.

Try:

- "Neha weds Karan on 28 November 2027 in Ludhiana. Haldi is the day before. Help me make the invitation."
- "Check this wedding card for mistakes."
- "We met on a train. Give us ideas for a card about that."
- "Write a WhatsApp invite and a reminder for our guests."

For a design made only for you, Claude helps you find an idea, shows a concept picture and writes a brief. You send the brief to EveryMoment, who reply with the price and time and make the card.

You save, pay for and publish the invitation yourself on everymoment.in.

## Birthdays and work anniversaries

For companies that use EveryMoment Event Mailer. Claude shows who is celebrating, prepares the LinkedIn or Instagram post, and previews the greeting emails.

Try:

- "Whose birthday is coming up this month?"
- "Prepare today's birthday post."
- "Preview today's greeting emails."

## Install

In Claude Code:

```
/plugin install everymoment --marketplace krushna53/everymoment-plugin
```

On claude.ai, open **Customize > Plugins > Add > Add marketplace** and enter this repository's address.

## What is included

| Type | Name | What it does |
| --- | --- | --- |
| Connector | EveryMoment Wedding | Lists wedding designs and what each page needs. Read only, no account needed. |
| Connector | EveryMoment Event Mailer | Contacts' celebrations, post drafts and greeting emails for your own company. Sign-in needed. |
| Skill | wedding-designer | Turns wedding details into a design choice and finished wording |
| Skill | custom-design | Ideas, a concept picture and a brief for a one-of-a-kind design |
| Skill | card-checker | Finds wrong dates, names and leftover sample text |
| Skill | wedding-messages | Invites, reminders, thank-you notes and reel scripts |
| Skill | birthday-posts | Prepares and publishes celebration posts |
| Skill | birthday-emails | Previews and sends greeting emails |
| Skill | mailer-setup | Connects LinkedIn, Instagram and your email sender |
| Command | /wedding-card, /new-design, /whatsapp-invite | Start an invitation, a custom design or messages |
| Command | /birthdays, /birthday-post | See celebrations or prepare a post |

## What it sends, and when

- The plugin has no scripts and runs no code on your computer. It connects only to `https://everymoment.in`.
- The wedding connector receives your design search. The wedding skills do not send it names, dates or photos.
- The Event Mailer connector works with the contacts in your own EveryMoment account after you sign in and allow access.
- Three actions reach other people: publishing a post, sending greeting emails, and sending one test email. Claude shows you exactly what will go out and waits for your yes each time.
- Claude never asks for your LinkedIn, Instagram or email password. You sign in on their own pages or on everymoment.in.

## Help and policies

Questions? [Contact EveryMoment](https://everymoment.in/contact). Read the [privacy policy](https://everymoment.in/privacy) and [terms](https://everymoment.in/terms).
