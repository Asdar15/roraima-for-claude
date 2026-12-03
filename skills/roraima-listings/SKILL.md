---
name: roraima-listings
description: "Create, copy, price and publish Roraima listings: units, seasons and special dates, calendar and closures, external calendars from Airbnb, Booking.com or Vrbo, what guests are asked before arrival, door locks and scenarios of a listing, which unit a booking gets, and the spaces of a structure. Use it for any work on the owner's listings."
---

# Listings

## From a new listing to a listing on sale

1. **Create** it with save_listing, without listing_id: type (nights for an accommodation, time_slots for a space booked by time slots, usage for equipment), name, price and, for nights and time slots, cancellation_policy (flex, moderate or strict). The type cannot change later. A new listing is switched off. To start from an existing listing, copy it with copy_of: the copy keeps photos, prices, seasons, booking settings and unit names, not devices, locks or automations, and its name ends with [CLONE] until it is renamed.
2. **Complete** it: booking settings with save_listing (check-in and check-out times, minimum and maximum nights, guests, weekdays), prices and closed days, what guests are asked. Photos, other price rules (weekend prices, discounts, cleaning fee, extra-guest surcharge), paid options, the tourist tax and VAT are set by the owner in the panel.
3. **Check** unmet_conditions in get_listing: each code is something still missing before sale, for example no_stripe_connect (the owner's Stripe account is not connected), structure_cin_missing (the structure has no national registration number, in Italy) or no_booking_config (the listing has no booking settings yet). Tell the owner in plain words what is missing and how to fix it, without the codes; search_guide explains how to clear each one.
4. **Publish** it with publish_listing: active (found on the site) or hidden (bookable only with its direct link). Guests can book as soon as it is on sale. switch_off_listing takes it off sale and keeps the bookings already made; delete_listing is final, and refused while bookings are open.

Texts are saved in the language passed in language, English by default: pass the language the owner wrote them in. On a listing that guests can see, a change to what they read and accept (name, description, arrival instructions, times, cancellation policy, page texts, unit names) waits for the owner's confirmation in the panel.

## Units

Units are identical copies of a listing, each with its own name, calendar and door: rooms of the same kind, or the beds of a dormitory, which is a shared unit where each guest takes one place and prices are per person. A different kind of place is a separate listing, and so is each apartment with its own registration number (CIN). unit_names adds units; archive_listing_units archives them for good, and only when no booking or closure is still to come.

## Prices and closed days

- The **base price** (set_listing_base_price) is per night, per time slot, or per person on a shared unit.
- A **season** (save_listing_season) multiplies the base price on its days (1.3 is 30% more) or closes them; at most 10 per listing, repeated every year unless said otherwise. Season ids change at every save: read them again with get_listing_prices before changing or deleting one.
- A **special date** (save_listing_date) sets the price of one day or closes it; at most 50 per listing.
- A new price applies to new quotes and bookings; bookings already made keep their price.
- save_unit_closure closes or reopens nights of one unit of a listing with two or more units. get_listing_calendar shows closed and taken nights, at most 92 at a time.

## External calendars

save_external_calendar connects the iCal export link of another portal to one unit, so that its bookings and closed dates reach Roraima. Pause stops it and keeps what it brought; remove_external_calendar also cancels the bookings it brought, so it fits only when the owner wants them gone. Bookings imported this way are cancelled or changed on their own portal.

## What guests are asked

get_guest_settings and set_guest_settings cover the «Guests» tab: whether guests give the names and documents of everyone staying, how their identity is checked (in person, by video, or by the Roraima Hub at the entrance), who registers each arrival, and the other questions asked at booking. An accommodation in Italy booked by nights must collect guest data by law, so that choice is fixed. Video and Hub checks use credits at each check-in. questions replaces the whole list: keep the question_id of every question that stays.

## Doors and scenarios of a listing

- set_listing_locks sets up to two doors, shared by every unit or of one unit; each guest gets their own code. Guest buttons and device commands never move an access lock.
- set_listing_scenarios links scenarios to each stay: before arrival, on arrival, on departure, during the stay, while vacant, and the buttons on the guest's page. Each field is saved on its own, and the answer says which were not saved and why.
- The devices that guests can use are set with set_unit_devices for one unit, or with set_device_listings (devices area) for every unit.

## Which unit a booking gets

On a listing with several units Roraima chooses a free unit for each new booking. get_unit_rules shows the order and the rules. propose_unit_rules turns the owner's words into a card of rules, which applies only when the owner confirms it in the panel. Rules look only at the stay (dates, nights, guests, how far ahead it is booked), never at who the guest is. set_unit_assignment switches the rules on or off and sets the order; only new bookings follow it.

## Spaces of a structure

get_structure_spaces and set_structure_spaces describe the rooms (one per unit) and the common areas of a structure, how long a space stays empty after its last sign, and the rest hours of each room. Presence in the spaces is computed only with a Roraima Hub at the structure.
