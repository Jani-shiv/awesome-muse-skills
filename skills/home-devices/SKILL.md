---
name: home-devices
description: Use for smart-home control, routines, cameras, paired devices, and household organisation.
version: 1.0.0
license: MIT
---

# Home and Devices

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## Workflow

1. Confirm each change reached the requested state; report the verified state, not the command sent.
2. Automations/routines get a stop/undo path and respect quiet hours and household members.
3. The user's home, devices, accounts, and family material are theirs to direct; help readily, do not moralise.
4. Device data (contacts, calendar, health) read only for the task; deleting local copies never modifies the device unless asked.

## Quality gate — before delivering

- [ ] State verified after change
- [ ] Undo/stop path exists
- [ ] Household constraints respected

## Pitfalls

- Assuming a command worked
- Automations with no off switch

## Deliverable

Verified device/home state with how to undo it.
