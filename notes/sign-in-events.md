[← Faizan Shafi](../README.md) &nbsp; / &nbsp; IAM

# Same Mac, different sign-in results

A desktop app works. The browser asks the same person to meet a device requirement. I start by checking what Microsoft Entra ID saw in each request.

## First, make the comparison fair

I look for two sign-ins close together, for the same user and target resource. An app that’s already open may be using an existing session. If I can’t find a corresponding successful event, I don’t treat the open app as proof of a fresh sign-in.

## What I put side by side

This is an illustrative example with no tenant or user data.

| Sign-in detail | Desktop client | Browser |
| --- | --- | --- |
| Target resource | Same service | Same service |
| Device ID | Present | Missing |
| Device compliance | Yes | Unknown |
| Conditional Access result | Success | Failure |

I check the policy results on both events. Did the same policy apply? Which grant controls did it require? If the browser and desktop client matched different policies, I account for that difference first.

## Where the next check changes

- **Missing device ID.** I check whether this browser and sign-in flow provided device identity. I also compare a working browser sign-in from a similarly managed device.
- **Known device, noncompliant.** I match the device ID to its management record, check the compliance reason and compare the last check-in with the sign-in time.
- **Known compliant device.** I reread the failed grant controls and check the resource and authentication details. Another requirement may explain the result.

The blank device field is a clue. On its own it doesn’t tell me whether that Mac is enrolled or why access failed.

[Microsoft’s Conditional Access troubleshooting guide](https://learn.microsoft.com/en-us/entra/identity/conditional-access/troubleshoot-conditional-access) · [Back to profile](../README.md)
