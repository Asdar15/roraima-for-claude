---
name: roraima-bookings
description: "Daily work on Roraima bookings: find and read bookings, record a stay agreed by phone or on another site, accept a booking paid at the property, cancel or move a booking, solve double bookings with external calendars, close to-dos, renew door codes, write to the guest, and check the reports to the Italian authorities. Use it for any question or change about the owner's bookings."
---

# Bookings

## Reading

list_bookings filters by dates, listing, unit, status and source: native (booked on Roraima), manual (recorded by the owner) or ical_* (imported from another portal). get_booking adds the price of each night, the tourist tax, and whether the booking is fixed to its unit. Guest names and contacts are never in these answers; the owner sees them on the booking's page in the panel, at panel_url.

## A stay agreed elsewhere

Three ways, chosen by who types the guest's data:
- register_booking records the stay now, with the name of the lead guest and, if the owner gives them, email and phone. It uses credits, as in the panel. With an email the guest receives the booking emails and the link to their page, where identity documents are handled. No payment is recorded.
- get_booking_form_link prepares the panel's «Register a booking» form with listing, dates and guests filled in, for an owner who prefers to type the guest's data in the panel. It saves nothing.
- get_booking_link gives the page of the listing with dates and guests chosen, for a client who books and pays online by themselves.

## Payment at the property

A booking paid at the property or by bank transfer waits for the owner's acceptance; without it, it is cancelled automatically at its deadline. accept_offline_booking accepts it. The payment is marked as received only in the panel, because that sends the guest the receipt and records the payment for the tax reports.

## Cancelling and moving

cancel_booking and move_booking work only when no money moves: bookings recorded by hand, unpaid or paid at the property, or a move at the same price. A booking paid online, a move that changes the price, and a booking imported from another portal are handled in the panel or on that portal, and the answer gives the address. move_booking refuses nights already taken; accept_warnings moves onto closed nights or outside the minimum and maximum nights, so it needs the owner's explicit choice. unit_id alone changes only the unit. A booking stays fixed to its unit once the guest has arrived, the door codes or the unit name were sent, the unit was chosen by hand, or it came from that unit's calendar.

set_guest_count changes how many people stay. With fewer guests the forms already filled in for the others are deleted for good; the price does not change.

## Double bookings

When two bookings fall on the same nights of a unit, or a stay imported from another portal falls on nights closed on Roraima, the later booking is frozen until the owner decides. list_booking_conflicts shows each conflict and its choices; resolve_booking_conflict applies one. The bookings a choice cancels cannot come back, and a booking with a payment on it is cancelled only from the panel: say what each choice keeps and cancels, and let the owner choose.

## To-dos

list_booking_todos lists what is open on a booking. A to-do about money or a legal duty (closed_in_panel_only) is closed in the panel; the others with close_booking_todo and a short note of what was done, never with names or contacts. A closed to-do does not reopen. A to-do about a door code that a lock refused closes by itself when the code is created.

## Guest access and messages

- renew_guest_access issues new door codes, or a new link to the guest's page, and the old ones stop working; a code that a lock cannot withdraw at once keeps working until the date in the answer. Codes and links are never shown.
- send_guest_message sends Roraima's own messages: the reminder with the link to the guest's page (at most once an hour), or the SMS with the door code again. There is no free text.
- save_guest_contact writes the guest's contacts on a booking recorded by hand or imported, or the phone that receives the door code by SMS.

## Authorities and approvals

get_compliance_status counts the reports of structures in Italy to the police (Alloggiati Web) and to the statistics offices (ISTAT): queued, waiting for guest data, stopped. Roraima sends them only while the owner keeps those switches on in «Compliance → Settings» in the panel, and every correction or new attempt is made from «Compliance → To do». get_approvals counts what waits for the owner in the panel: identity checks («Identity verification» in the menu) and guests' refund requests (the number next to «All bookings», and the «To verify» box of the booking); it adds the undelivered messages, which the panel shows in the «To verify» box of their booking, and the blocked reports, which wait in «Compliance → To do». Both only count; the owner decides each item in the panel.
