# Intune-iPhone-MDM-Project
Hands-on Microsoft Intune lab: enrolling and managing an iPhone with compliance policies, Wi-Fi profiles, app deployment, and remote actions.


# Intune iPhone MDM Lab

## Overview
In this lab I used **Microsoft Intune** to manage an iPhone 11 (iOS 18.7.1) the way an IT team would manage a company or BYOD phone. I enrolled the device, enforced a compliance policy, pushed a Wi-Fi profile, deployed an app, ran remote actions, and then offboarded the device.

**Goal:** Get hands-on practice with the full MDM lifecycle: enroll, secure, configure, deploy, and offboard.

## Tools Used
- Microsoft Intune (30-day free trial) and the Intune admin center
- Microsoft Entra ID (test user with an Intune license)
- Apple MDM Push Certificate
- Intune Company Portal app (iOS)
- iPhone 11 (personal enrollment)

## What I Did

### 1. Set up the tenant and test user
Created a Microsoft tenant with the Intune trial, then added a test user in Entra ID and assigned an Intune license.

### 2. Added the Apple MDM Push Certificate
Intune needs this certificate to communicate with Apple devices.
**Devices > Enrollment > Apple > Apple MDM Push Certificate** > download the CSR > create the certificate on Apple's site > upload the .pem file in Intune. Status showed **Active**.

![Enrollment](MDM/ConfigureMDM.png)

![Push certificate active](MDM/ApplePushCert.png)

### 3. Enrolled the iPhone
Installed **Company Portal**, signed in as the test user, completed the setup screens, and installed the management profile in iPhone Settings. The device appeared in **Devices > iOS/iPadOS** and showed as **Compliant**.

![Device enrolled](MDM/iOSCompliancee3.png)

(MDM/DeviceOverview.png)

### 4. Created a compliance policy
Policy name: **iOS Baseline - Lab**
- Blocks jailbroken devices
- Requires a minimum OS version
- Assigned to the test user/group

(A passcode requirement was left off on purpose, because this is a shared test phone.)

![Compliance policy](screenshots/03-compliance-policy.png)

### 5. Configured a Wi-Fi profile
Policy name: **iOS Wi-Fi - Lab**
Template: iOS/iPadOS > Templates > Wi-Fi. Set the SSID, enabled auto-connect, and assigned it to the group. Status showed **Succeeded**. *(Network name and password are not included in this repo.)*

![Wi-Fi profile](screenshots/04-wifi-profile.png)

### 6. Deployed a managed app
Added **Microsoft Edge** as an iOS store app and assigned it as **Required**.
**Apps > iOS/iPadOS > Create > iOS store app > Search the App Store > Assignments > Required**.
After syncing, Edge installed on the iPhone and Intune showed it as **Installed**.

![Edge assignment](screenshots/05-edge-assignment.png)
![Edge installed](screenshots/06-edge-installed.png)

### 7. Ran remote actions
From the device page in Intune:
- **Sync:** pushed new policies and apps to the phone right away. Sync status showed Policies: 2 of 2 succeeded and Applications: 1 offered.
- **Remote lock:** locked the phone from the admin center.
- **Retire:** removed Intune management from the phone (see next section).

![Sync status](screenshots/07-sync-status.png)

### 8. Offboarding: Retire vs Wipe
| Action | What it does | When IT uses it |
|---|---|---|
| **Retire** | Removes company management, managed apps, and policies. Personal data stays. | Personal (BYOD) phones, or when an employee leaves |
| **Wipe** | Factory-resets the whole device. | Company-owned devices, or lost/stolen devices |

I used **Retire only**. After it ran, the management profile was gone from **Settings > General > VPN & Device Management**, and personal data was untouched.

![Profile removed](screenshots/08-profile-removed.png)

## Issues I Ran Into
- **App install stuck on "Pending":** Edge stayed Pending for a while. I unlocked the phone, made sure it was signed into the App Store, accepted the install prompt, and synced from both Company Portal and Intune. It then installed.
- **Intune still listed the device after Retire:** The management profile was already removed from the phone, but the device record stayed in Intune for a while. The admin center updates separately from the phone.

## What I Learned
- How MDM enrollment works on iOS, including why the Apple push certificate is required
- The difference between compliance policies (rules) and configuration profiles (settings)
- How managed apps get deployed and how to check install status
- When to use Retire and when to use Wipe during offboarding
- How to troubleshoot a stuck deployment

## Notes
This was a lab environment using a test tenant and a test user. Personal details (device serial number, Apple ID, tenant name) have been blurred or removed from the screenshots.
