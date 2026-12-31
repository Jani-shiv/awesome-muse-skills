---
name: home-devices
description: Use for smart-home control, routines, cameras, paired devices, and household organisation.
version: 2.0.0
license: MIT
---

# Home and Devices

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use when smart-home devices, routines, cameras, or paired devices need controlling, checking, or automating.
Also use when a device state is uncertain, an automation misbehaves, or household organisation depends on device data such as contacts or calendar.

## Inputs to collect

- Devices involved, their rooms/locations, and how they are controlled
- The exact desired state, and how it can be verified after the change
- Household constraints: quiet hours, other members, and shared spaces
- Existing routines or automations that might conflict with the change
- Undo or stop requirements if the change does not work as expected
- Whether the task involves device data (contacts, calendar, health) and its scope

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

## Example prompts

```
Set up an evening routine for [rooms/devices]: lights to [setting], [device] off, and doors checked at [time]. Include quiet-hours rules and a single command to stop or undo the whole routine.
```

```
Check the current state of [devices] and confirm each one actually reached [desired state]. Report the verified state of each device, not just that commands were sent.
```

```
My [device] automation runs at the wrong time since [change]. Walk through likely causes, check the schedule and triggers with me, and propose a fix with a rollback if it does not work.
```

## Output format

- A verified report of each device's actual state after the change
- Automation definitions with triggers, quiet hours, and a stop/undo path
- Household constraints respected and stated in the setup
- Clear instructions for reversing any change

## Related skills

- [`troubleshooting`](../troubleshooting/SKILL.md) — diagnoses devices and automations that stop working.
- [`privacy-approvals`](../privacy-approvals/SKILL.md) — keeps household data and permissions under the user's control.
- [`workflow-automation`](../workflow-automation/SKILL.md) — connects home routines with wider automations.
