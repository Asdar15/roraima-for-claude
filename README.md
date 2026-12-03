# Roraima for hosts

Roraima is a European platform where owners of holiday rentals and other bookable spaces sell stays directly to
their guests, with smart locks and supported devices for self check-in. This plugin lets an owner run their Roraima
account from Claude, with the same checks as the Roraima panel.

## What is inside

- **The Roraima for hosts connector**, at https://roraima.io/mcp/host. It is the connector listed in the Claude
  directory under the same name: if you already use it, Claude keeps one set of tools.
- **Skills** that explain to Claude how a Roraima owner account works and which tools to use, in which order: what
  waits for your confirmation and what stays in the panel; listings, units, prices, seasons and the calendars of
  other portals; bookings, double bookings, to-dos, door codes and messages to guests; devices, scenarios,
  automations and commands. Claude reads a skill only when the task needs it.

## Before you start

You need a Roraima seller account (https://roraima.io), and you connect with its main administrator. The first time
Claude uses the connector it opens the Roraima sign-in page, where you choose which parts of the account Claude may
use: bookings, listings, devices, and device commands, which start switched off. You can disconnect Claude at any
time from the "Connected AI" page of the Roraima panel.

## Examples

- Which arrivals do I have in the next 30 days, and what is still to do for each booking?
- Raise the price of my sea-view room by 10% from 1 to 15 December.
- Copy my scenario "Light On" and call it "Test".
- Where do I set the check-in time of a listing?

## What the plugin runs and sends

The plugin is text only: the skills and the address of the connector. It runs no program on your computer and
stores nothing. After you sign in, Claude sends your requests to https://roraima.io/mcp/host and to no other
address. Anything that cannot be undone or that reaches a guest, such as publishing a listing, deleting, starting an
automation or writing to a guest, waits for your confirmation in the Roraima panel. Payments, refunds, the tourist
tax, legal texts and guests' documents stay in the panel, and the tools never return guests' names, contact details
or documents. Roraima processes your data as described in its privacy policy: https://roraima.io/privacy-policy/.

## Help

Guide: https://roraima.io/roraima-in-your-ai/. Support: info@roraima.io and https://roraima.io/contacts/.

## License

Apache License 2.0, see LICENSE. The license does not cover the Roraima name and logo.
