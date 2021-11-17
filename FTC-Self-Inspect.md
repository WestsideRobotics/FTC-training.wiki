
## Introduction

This page describes the Self Inspect screens in the FTC Driver Station (DS) app and the FTC Robot Controller (RC) app.

These screens provide a snapshot of device status, as it relates to FTC rules for the control system.  These rules are described in each season's [Game Manual 1](https://www.firstinspires.org/resource-library/ftc/game-and-season-info), and many are summarized in that manual's Field Inspection Checklist.

The Self Inspect screen is meant only as a quick, handy reference to help teams confirm that certain control system elements are up-to-date and properly configured.  Self Inspect also helps teams prepare for Field Inspection at an FTC tournament, but is **not** a comprehensive or official standard of compliance with FTC rules.

The challenge is to maximize useful information in a small screen.  The Self Inspect layout and graphics evolve with FTC requirements; this page clarifies some potentially confusing items.

## Technology

Pairing technology is a key aspect of Self Inspect reporting.  It's helpful to remember that RC phones host via WiFi Direct, while Control Hubs host via standard, or 'infrastructure', WiFi.  

FTC teams know that RC and DS phones must have Airplane Mode on, and WiFi on, but not connected to any standard/infra WiFi host such as an internet router or hotspot.  It's best if the phones are set to **Forget** any local WiFi networks.


FTC control devices may use these combinations:
- DS phone, RC phone
- DS phone, Control Hub
- Driver Hub, RC phone
- Driver Hub, Control Hub

This means that the Self Inspect screens can report as follows:
- on the RC phone for itself
- on the DS phone for itself
- on the Driver Hub for itself
- on the DS phone for a paired RC phone
- on the DS phone for a paired Control Hub
- on the Driver Hub for a paired RC phone
- on the Driver Hub for a paired Control Hub

These combinations require slight differences in Self Inspect categories reported, graphics, and pass/fail results.

For example, a Control Hub is capable of hosting a paired DS phone, while connected to standard WiFi.  This is not recommended, and is reported in Self Inspect.

Likewise a Driver Hub is capable of pairing with an RC phone, while connected to standard WiFi.  This is also not recommended.



Below are 2 sections, one for DS phone (with RC phone and Control Hub), and one for Driver Hub, also with RC and CH.


## Section 1: DS phone

For comparison, here are clean Self Inspect screens from DS and RC phones, running the **released version 6.2**.

![01-05 6 2 DS self inspect - DS+RC](https://user-images.githubusercontent.com/16273187/120371942-6a26a800-c2cb-11eb-8d11-fceb5878fd4d.png)

Here are clean Self Inspect screens from DS and RC phones, **running this PR**.

![10-31 PR DS+RC self inspect phone - all OK](https://user-images.githubusercontent.com/16273187/120372263-c984b800-c2cb-11eb-80e1-63dad93378cd.png)

The `RC Password` status for RC phone seems unnecessary.  That password (unfortunately) cannot be changed by the user; it will never be "password" as with Control Hubs.  Rule RS07 and the Inspection Checklist clearly apply the password requirement only to Control Hubs.  **Suggest omitting this for RC phones.**

On the DS phone, the RC Self Inspect screen (not shown) is identical to that on the RC phone, but without the 3-dots menu at top right.   That menu is discussed separately at the end of this report.

============

To illustrate rejected items, here are several 'not clean' self-inspection reports:

![19-20-16 PR self inspect - all bad](https://user-images.githubusercontent.com/16273187/120372632-47e15a00-c2cc-11eb-86a3-df74c98c4537.png)

When paired with an RC phone, the DS phone should **not** have an active `Standard WiFi Connection` to anything (hotspot, internet router, Control Hub, etc.), even though it's possible.  A status of Yes is rejected here.

These DS reports reject a non-FTC-legal `WiFi Direct Name`.  Such a name cannot be created in the DS app's Settings, under Driver Station Name.  But it can be entered in the DS phone's Android WiFi Direct settings. 

Under `Apps Installed`, the RC app is rejected not for its version, but for being installed on a DS phone.  Likewise a DS app must not be installed on an RC device.

The right-side screen is from an obsolete ZTE Speed, to cause rejection of the Android version.  But the report also lists `Driver Hub OS Version`; this inspection was done from a Moto e4 DS phone!  This report also accepts the RC app version 5.4, not legal now.  Looking into the **source of these anomalies** might reveal loopholes affecting legal hardware.

============

Moving from RC phones to **Control Hubs**, still from DS phone, here are clean and not-clean **RC self-inspections**:

![26-24 PR RC self inspect CH - good+bad](https://user-images.githubusercontent.com/16273187/120372662-50d22b80-c2cc-11eb-8e34-1805f5e5a545.png)

The right-side screen is from an old Dragonboard Control Hub, to cause OS rejection.  Note the color change for low CH battery, and rejection of the default "password".

And here are not-clean **DS self-inspections**, paired to Control Hub, with and without DS WiFi enabled:

![22-23 PR DS self inspect CH](https://user-images.githubusercontent.com/16273187/120372691-57f93980-c2cc-11eb-91c6-b4d542a43f91.png)

The right-side **No/Red** rejection (circled) is an artifact of the DS WiFi being disabled while connected to a Control Hub.  It changes to **Yes/Red** if this DS phone re-enables WiFi and tries to pair with an RC phone, but **also** auto-reconnects to the Control Hub network.   It then changes to **No/Green** if that Standard/infrastructure connection is closed (Forget network).

=============

## Section 2: Driver Hub

For comparison, here are clean Self Inspect screens from the REV Driver Hub, running the **released version 6.2**.

![50-51-52 6 2 self inspect on DH - all OK](https://user-images.githubusercontent.com/16273187/120372719-60ea0b00-c2cc-11eb-81c7-95aad41d49df.png)

===========

For pairing to an RC phone, the Driver Hub should *not* also have an active `Standard WiFi Connection` to anything (hotspot, internet router, Control Hub, etc.), even though it's possible.  From this PR, these **DS reports** show the difference:

![60-61 PR DS self inspect on DH - phone - StdWiFi](https://user-images.githubusercontent.com/16273187/120372742-69424600-c2cc-11eb-87ff-a55c7ae21b53.png)

However when connecting to a Control Hub, the Driver Hub *does use* Standard WiFi.  Here a Yes is correct on the DS report:

![55 PR DS self inspect on DH - CH - all OK](https://user-images.githubusercontent.com/16273187/120372768-73fcdb00-c2cc-11eb-9a68-71bc3913a0ef.png)

Note that `Airplane Mode` has been omitted from the DS inspection, only for Driver Hub.  The current version of **Rule RS07** excludes the Control Hub, but **doesn't exclude the Driver Hub** -- which does have an Android setting to turn Airplane Mode on or off.  I suggest **reinstating this** to Self Inspect, **or** arranging a clear exclusion in Rule RS07.

===========

Here are clean Self Inspect screens from the Driver Hub, for **Robot Controller** (phone and Control Hub), running this PR.

![56-57 PR RC self inspect on DH - all OK](https://user-images.githubusercontent.com/16273187/120372789-7bbc7f80-c2cc-11eb-97cc-0af7eab540fa.png)

On these screens, the `Standard WiFi Connected` status does actually refer to the RC device (phone or Control Hub), not the DS device (Driver Hub).  The RC phone is capable of connecting to an outside hotspot or internet router, and it shouldn't.  The Control Hub must use its Standard WiFi to connect to the Driver Hub displaying this report.

Again, the RC Password status for RC phone is probably not needed.

===============

Here are some 'not clean' inspections for RC phones, from the Driver Hub:

![58-59 PR RC self inspect on DH - phones - all bad](https://user-images.githubusercontent.com/16273187/120372822-8545e780-c2cc-11eb-9300-7fdb723a5bf9.png)

The `Hub Firmware` status of N/A indicates no Expansion Hubs are connected to the RC phone.

The DS app must not be installed on an RC phone.

## Note on DS Menu

The DS Self Inspect screen has a 3-dots menu at top right.  Likewise for the RC Self Inspect screen, on the RC phone.  The menu's only entry does work, per this sequence:

![14-15 PR RC self inspect on RC - phone - Disconnect composite](https://user-images.githubusercontent.com/16273187/120372862-90991300-c2cc-11eb-9ffa-e05f7a556f56.png)

However the FTC apps now **quickly re-connect automatically**.   This Disconnect action seems out-of-place in Self Inspect, and the DS phone's Pairing menu already offers "None - Do not pair with any device" -- with a longer-lasting effect.

It's possible this Disconnect feature was placed here to allow quick robot shutdown in case of a Field Inspection malfunction.  If not needed, this feature may be evaluated for removal.

## Other Notes

Each inspection screen updates automatically, with or without a Restart Robot.  This allows quick verification that issues have been resolved.

**Minor suggestions:**
- `RC Password` result "Not default" does not apply for RC phones.  Could omit, or list "N/A" with check-mark.
- Consider reinstating `Airplane Mode` for DS inspect on Driver Hub, or changing Rule RS07.
- Could omit 3-dots menus (see end of report).
