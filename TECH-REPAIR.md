# Useful Links
* [Useful Links](https://ubreakifix.atlassian.net/servicedesk/customer/portal/6/topic/05c2a62a-3977-4d3f-9acc-28124760f762)
* [Check In Guide](https://portal.ubif.net/kbase/article/8901)
* [Google T-R Code's](https://docs.google.com/spreadsheets/d/1gVtPvpKCrYkWNqPaTGRp73s5GlnT_KGPP1A1eqdwVAY/edit#gid=2116025371)
* [Google Motherboard List](https://docs.google.com/spreadsheets/d/1z78zarBKDz5d9Rciycf5RTsoOAyZMV9ix-mcu4dr4Jc/edit#gid=466229766)
* [Google Reset](https://docs.google.com/document/d/102L4BQcB7ci78kAfD0kfrrZFDAI9c-FsBhd2Go5ENu0/edit)

# Portal Tutorial

## The Top Bar
* Store Location (This determines the notifications)
* Trainings / Notifs / Mail / Messages
* The page is a single webpage that constantly changes so it stays speedy

# Leads Tutorial
## The Basics
* Create a lead when a prospective customer calls

* Contact (call and email) customers when leads are created; during this contact make sure to set an appointment time, manage device and parts on the lead, and change the lead status

* Contact (call or email) customers when appointment times are missed

* Check-in the customer from the lead when they come into the store

6R's of Troubleshooting

* Restart: perform a soft or [hard restart(opens in a new tab)](https://portal.ubif.net/kbase/article/130)

* Remove power: remove or disconnect the battery, then [power flush(opens in a new tab)](https://portal.ubif.net/kbase/article/131)

* Reseat: [reseat the flexes(opens in a new tab)](https://portal.ubif.net/kbase/article/134) involved in the symptom

* Replace: Replace any part involved in the symptom chain. Test the part using the frankenstein method.

* Restore: If the issue persists, perform a [restore(opens in a new tab)](https://portal.ubif.net/kbase/article/3267). This erases the device and restores it to factory settings, and usually makes sure the device is using the most up-to-date operating system. This is the last possible step we can perform from a troubleshooting perspective and should be used as a last resort. (Exception: you may perform a restore before other troubleshooting steps if a device is sealed solely with adhesive. In these cases, we have no easy way to access the internal hardware without breaking a factory, OEM seat—and potentially breaking a factory part in the process. Seek customer permission for a restore. If the restore resolves the symptom, then we know we don't have to open the device. If the issue persists post-restore, we know we have to proceed to the hardware troubleshooting steps.)

* Replace: If the symptom persists, then the motherboard or entire device needs to be replaced. The exception to this is if you can repair the motherboard at the component level.

# Training
## Apple Training
### RepairCal 
1. Verify IMEI **(Ususally found in the ABOUT section in Settings)**
    1. *IF NOT "Fail the repair as Non-Matching Device and refer the customer to contact Asurion at the number dialed for original claim creation"* 
    1. ![1](https://training.portal.ubif.net/RepairCal3/RepairCal+Instructions/assets/ZTCyZp_tDfxb5-m5_tovXYMuv1diJ-Jk5.jpg)
1. Identify Model
    1. *IF NOT "Fail the repair as Non-Matching Device and refer the customer to contact Asurion at the number dialed for original claim creation"*
> Some companies like Apple use color specific LCM's
1. Check against required models chart
    1. *IF NOT "Calibration is not required for this repair!  You may exit the instructions and follow the work instructions for the appropriate model."*
1. Identify Part SKU Part 1.
    1. ![3](https://training.portal.ubif.net/RepairCal3/RepairCal+Instructions/assets/WgpbG1rjZWzXbeHm_OiVe8zfmwizqGGap.jpg)
    1. *IF NOT "The LCM-Kit SKU must match the Part SKU on the repair ticket. Try to locate the matching part. If you are unable to locate the matching part, process the repair as No Repair - Parts Out of Stock."*
1. Does SKU start with APA or 661? If so it requires Calibration
1. Repair CAL Prep
    1. Find My iPhone (FMIP) must be disabled on the customer's device before the repair.
        1. Found under **ICLOUD** in settings
    1. RepairCal requires the customer's device to be running iOS 10.3 or later.  Beta and Jailbroken iOS versions are not supported.
    1. You must add the Part Number to the repair ticket before calibration.(Do not update the status to "Part Installed" until after RepairCal is complete.)
    1. If the device is powered on before calibration is performed, you will see "Face/TouchID Failed to Activate."  This is normal and should be resolved by calibration.
> MAKE SURE IPHONE BATTERY IS ABOVE 20%!

## THE REPAIR
Required before proceeding
1. MacBook with RepairCal software (if software update is needed see RepairCal software updates)
1. Apple Lightning to USB Cable
1. Apple 5W or 12W USB Power Adapter
1. Internet Connectivity
1. Microfiber Cloth
![8](https://training.portal.ubif.net/RepairCal3/RepairCal+Instructions/assets/FJ-GOlvbEBZYpdqb_FDC-Oen092iAiDnD.jpg)

1. Attach Power and Open Device
1. Connect to WIFI or MIFI
1. Open RepairCal
1. Connect to ITunes and cancel auto sync after dismissing other prompts
1. Quit ITunes
1. Check if any errors in completing calibration ususally a bad cable and just need restart process
1. Clean Lightning Port
    1. Use an ESD safe nylon brush and a few drops of 99% isopropyl alcohol to clean the lightning port.
    1. Gently brush and scoop any dirt/debris outward from the port.
    1. Allow one minute to dry
1. Check LCM Connections for damaged pins 
    1. *IF DAMAGE "Repair Unsuccessful: Follow your Unsuccessful Repair/Escalation procedures including contacting your support line."
> Always use new LCM Adhesive 
1. Open Finder 
    1. **MAKE SURE TO UPDATE NOT RESTORE** Restoring will erase customer data
1. Update in ITunes by going to *Summary*
1. Exit RepairCal
1. Perform IPhone post testing instructions & Fill out Repair Ticket

## Apple Service Toolkit: System Configuration
Check list
* System Configuration is for APA / LL661 parts only.  (*UBIF users, see SKUs matrix linked below.)

| Model               | Battery  | Screen |Camera|
| ------------------- | -------- | ------ | --- |
| iPhone 6S           | No<br>   | RC<br> |     |
| iPhone 6S Plus      | No       | RC     |     |
| iPhone 7            | No<br>   | RC<br> |     |
| iPhone 7 Plus       | No<br>   | RC<br> |     |
| iPhone 8            | No       | RC<br> |     |
| iPhone 8 Plus       | No       | RC<br> |     |
| iPhone X            | No\*<br> | RC     |     |
| iPhone XR           | Yes\*    | RC     |     |
| iPhone XS           | Yes\*    | RC<br> |     |
| iPhone XS Max<br>   | Yes\*    | RC     |     |
| iPhone 11           | Yes      | RC     |     |
| iPhone 11 Pro       | Yes      | RC<br> |     |
| iPhone 11 Pro Max   | Yes      | RC<br> |     |
| iPhone SE (2nd gen) | Yes      | RC     |     |
| iPhone 12           | Yes      | Yes    | Yes |
| iPhone 12 Mini      | Yes      | Yes    | Yes |
| iPhone 12 Pro       | Yes      | Yes    | Yes |
| iPhone 12 Pro Max   | Yes      | Yes    | Yes |
* [Check that the IMEI matches](https://github.com/tconklin-champlain/Tech-Journal/wiki/TECH-REPAIR#repaircal)

* Find My iPhone must be disabled.

* iOS Version requirements vary by model and are listed at the beginning of this document and in section: iOS Version.  For all models, beta and jailbroken versions are not supported.
> CHECK WITH CUSTOMER BEFORE UPDATING OS
* The correct Sub-Status must be set on the ServiceBench Work Order (*does not apply to eTicket users):
* In Home - Service in Process (HSP) for Remote Tech jobs
* Carry In - Assigned to Technician (AAT) for In-Store jobs

* On the repair ticket, do not update the part status to "Part Installed" until after System Configuration is complete.

* The iPhone must be booted into Diagnostics Mode and on the "Waiting for support" screen before selecting System Configuration.  Accessing Diagnostics mode from iPhone Settings does not work.

## Logging into ATS2
1. GOTO diagnostics.apple.com
1. Boot IPhone into Diagnostics Mode
1. Use the Information at bottom right to get serial number and other info
1. On AST2 Click + -> Diagnostics and Tools -> System Configuration

## AST2 Setup
1. Wait for Email

# Google 
> Notes on Pixel devices <br>
* Never use metal pry tools to open.
* Make sure the corners on the frame are not bent.
* Make sure to use primer with OEM adhesive.
* Use the available fixtures on EVERY repair.
* Have the teardown guide open while repairing the device.
* Below you will find the service guide for each device along with any notes/tips for the device.

## Advice from expert on original Pixel and Pixel XL
This device is front loaded, meaning you MUST remove the glass/LCD before gaining additional entrance. It is suggested to use a hot plate set at 65ºC for 5-10 minutes in combination with a suction cup tool such as the iSclack to remove the display. Be weary not to insert the pick/spudger too far under the top or bottom edges of glass to ensure it doesn't contact and crack the LCD. Performing a glass/LCD replacement only is extremely simple. Once the front is removed from the remainder of the device all that is needed is to remove and replace the adhesive using a pre-cut adhesive kit. Once open you will find a clean and uncluttered component layout. Be weary of any gray EMI tape that is present on any component you may be replacing. If the new component does not come with the tape pre-installed you must transfer it from the original to the new part. Also, the two antenna coaxial cables found on either side of the motherboard are held in place using multiple antenna channels and guides. This is to ensure the coaxial cable is not being pinched by the housing or sandwiched under any other component. Keep this in mind when re-installing them and ensure they are properly cable managed again.

> The above videos show a Pixel, not Pixel XL, being taken apart, but with the exception of the size of the device and battery the only thing that differs in how they're put together is the fact that the proximity sensor is adhered to the mid chassis on the smaller Pixel. On the Pixel XL it is on the board only, meaning one does not need to be as cautious when removing the mid chassis on the Pixel XL. As such the teardown steps taken in the videos above can also be applied to the Pixel XL.




### Asurion U.S. Mobility Repair Operations Guide

| Client/Carrier<br>                            | Frontline Claims Phone Number | Cracked Screen                                   | Battery                     | Screen Malfunction |
| --------------------------------------------- | ----------------------------- | ------------------------------------------------ | --------------------------- | ------------------ |
| AT&T<br>                                      | 888-562-8662<br>              | Yes<br>                                          | Yes                         | Yes                |
| Verizon<br>                                   | 888-881-2622<br>              | Yes                                              | No                          | No                 |
| Cricket<br>                                   | 855-309-8342<br>              | Yes                                              | No<br>                      | No                 |
| US Cellular<br>                               | 888-864-0428<br>              | Yes 
| (Device Protection+ Ultimate and ACS only) | Yes (DP+ Ultimate only)<br> | No                 |
| Tracfone (\*Straight Talk customers only)<br> | 866-598-4874<br>              | Yes                                              | No                          | No                 |
| Samsung Premium Care                          | 866-371-9501<br>              | Yes                                              | No                          | No                 |

1. Asurion Same Unit Repair Program:
    1. Advanced Exchange (AE): Allows the customer to have a replacement device mailed to their home.
    1. Same Unit Repair (SUR): Fixes a customer’s current device. If a device cannot be repaired in-store, then the customer can choose to move their claim to an AE. In some scenarios, the customer may need to pay a higher deductible for AE. 
1. Is it in scope? If not suggest connecting to claims or going to http://www.phoneclaim.com/
1. Claim Filling
    1. The Customers Information (name, phone number, and email address).
    1. Device IMEI: note the serial number for the device is listed above the Device IMEI section.
    1. Lead Location, Type and Source.
    1. Company name.
    1. Device type: in this section, the device type may or may not be present. This won't impact a technician's ability to triage or repair the device.
![](https://articulateusercontent.com/rise/courses/ya4jeMDODdt6krhQTgStSWNYy1g6FBy3/RNTIlyrsaT5SkoF7.jpg)

## Customer Interaction
1. Greet the customer nicley and learn their basic info like first and last name
1. Next Steps
    1. Go into Portal into the leads section and find the Asurion-Mobility lead associated with this customer’s claim. Use the search function to look them up by name, phone number, or claim number.

    1. Then make sure that the device the customer has brought into the store matches the description on the lead. If “Device Type” isn't present, check that the description of the part reserved on the lead matches the model and color of the customer’s device.

    1. Lastly, verify that the serial number or IMEI matches the device brought into the store.
1. Check that the lead in the claim is all correct

## Check List Before Repairs:
1. Confirm the device powers on.
1. Front and rear cameras.
    1. Note: Test to see if the camera displays an image on the screen.
1. Microphone, Speaker, and Volume Buttons.
1. Proximity sensor.
1. Charging Port.
1. Check the screen area and frame of the device on all edges for damage (bent, damaged bezels, or separation).
1. Check ALL buttons for functionality including, but not limited to, home button, volume buttons, and Power button.
1. Check that the case is free from bulging.
1. Check that the device is free from physical damage beyond the front screen (broken back glass, bent housing, water damage, etc).

## Check List After Repairs
1. Device powers on
1. Full screen touch sensitivity
1. Battery is free from physical damage/swelling
1. Screen brightness
1. Front and Rear cameras- Only test to see that the Camera displays an image on the screen (DO NOT take a PHOTO or VIDEO or access the Photo/Video Gallery)
1. Microphone, Speaker and Volume buttons 
1. Proximity sensor 
1. Charging port
1. Screen is flush with the frame of the device on all edges
1. All menu operations all functional 
1. On all Phone Models that have Touch ID/Face ID, please have the Customer test for full functionality  
1. All buttons are functional, including but not limited to, home button, volume buttons, and Power button
1. Front screen and back glass are free from physical damage
( If AT&T Asurion Mobility )
1. Wipe down the customers phone with a cloth to remove exterior dirt.
1. Blow out all ports to clear out any debris. 
1. Place the customers phone in the UV sanitation machine and wait for the sanitation process to complete. 
---

# Hands On Notes
If needed, the iPhone 12/12 Pro Screw Mat template can be downloaded below and printed on card stock. This is sized to fit the 160x177mm Magnetic Pad on the Product Engineering Recommended Tool List.
