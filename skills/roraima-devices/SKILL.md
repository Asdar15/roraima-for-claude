---
name: roraima-devices
description: "Smart devices on Roraima: add locks and sensors from connected TTLock or Minut accounts, rename devices and their parts, choose what guests may use, link devices to listings, build scenarios and automations with triggers, create virtual devices that add up energy or its cost, read the live state and the device log, and send commands. Use it for any work on the owner's devices, scenarios or automations."
---

# Devices, scenarios and automations

## Devices

- list_devices gives every device as last saved: its actions, its parts and the listings it serves. get_device_status asks the device for its state now. list_device_events is the log of the actions sent, the door openings and the sensor alerts.
- A device has parts, such as the channels of a relay, and each part has its actions. get_device shows them with the names the owner gave. save_device renames the device, its parts and its actions, switches it off in Roraima, or sets the space where it stands. Connection settings and credentials are changed only in the panel.
- The accounts of device brands (TTLock, Nuki, Minut, Shelly) are connected in the panel; list_connected_accounts shows them. list_account_devices shows what a connected TTLock or Minut account offers, and add_account_devices adds the chosen ones. A new device pays a monthly fee in credits from the start; when the fee is above zero, the request waits for the owner's confirmation with the amount. Shelly, Home Assistant, Zigbee and Matter devices are added in the panel. remove_device is final: a removed device comes back only as a new device, with its fee.

## What guests can use

- set_actions_for_guests chooses, part by part, the actions that people who book can use from their page; "status" lets them read a part. Until the owner chooses, guests can do nothing on a device.
- set_device_listings gives the complete list of listings whose guests share a device, in every unit; a listing left out is unlinked. set_unit_devices (listings area) gives the complete list of devices of one unit. A listing serves at most 10 devices.
- Access locks are set on the listing with set_listing_locks and follow their own rules: guests open them with their code, never with a button, a command or a scenario started from here.

## Scenarios and automations

A scenario is a saved sequence of steps: device actions and waits, up to 9. An automation is a scenario whose first step is a trigger, so it runs by itself: at set times (on a schedule), when a reading crosses a value, when a state changes, when a condition lasts, or in a time window when a condition holds.

- Read list_scenarios first: it gives the steps, their devices and where each scenario is used. Codes and secrets inside the steps are hidden, so when changing a scenario keep every unchanged step with {"keep_step": n}; otherwise its hidden parameters are lost.
- save_scenario creates, changes or copies a scenario, and steps replaces all the steps; the exact format of each step is in its description. The actions of each device come from list_devices. A new scenario is saved switched off.
- start_automation switches an automation on, and from then it uses credits every day; stop_automation switches it off and keeps it. A scenario without a trigger runs at each stay of the listings it is linked to (set_listing_scenarios), or once, now, with run_scenario.
- Changing the steps of a running automation, or of a scenario linked to a listing, waits for the owner's confirmation; name and description change at once. delete_scenario is final and unlinks the scenario everywhere.

## Virtual devices

save_virtual_device creates a device that calculates from other devices: the sum of one measure, the energy used since a moment (each guest's arrival, the day, the week, the month, a date), its cost at a price per kWh, or the average, the maximum and the minutes on. It shows the result like a sensor that scenarios can use, and pays the monthly fee like any device.

## Commands

command_device and run_scenario act on real devices now, as Test in the panel, and use credits. They are available only when the owner ticked «Device commands» while connecting the AI. Say what a command will do in the place before sending it, and send it only on the owner's clear request.
