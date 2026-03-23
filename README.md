# 🔐 Entra ID: Password Protection & Smart Lockout

## 📌 Project Overview
This lab is a hands-on Entra ID lab demonstrating core identity security measures, including smart lockout configuration and custom banned password enforcement to prevent brute-force and password spray attacks.

## 🛠️ Skills & Technologies Demonstrated
* **Identity Platform:** Microsoft Entra ID
* **Authentication Security:** Configuring Smart Lockout thresholds and durations to mitigate brute-force attacks.
* **Credential Protection:** Implementing and enforcing a Custom Banned Password list to prevent predictable password usage.
* **Policy Enforcement:** Enforcing tenant-wide authentication security policies.

## 📖 Business Scenario
"Wayne Enterprises" requires advanced credential protection to prevent bad actors from guessing employee passwords or launching brute-force attacks against the directory. As the acting Identity Administrator, the objective is to configure Smart Lockout to freeze accounts after 5 failed attempts and enforce a custom banned password list blocking predictable terms like "Gotham" or "Wayne" from being used in user passwords.

---

## 🚀 Step-by-Step Implementation

### Phase 1: Configure Custom Smart Lockout
Established lockout thresholds to automatically defend the directory against brute-force and password spray attacks.

1. Navigated to the [Microsoft Entra admin center](https://entra.microsoft.com) and authenticated using Tenant administrator credentials.
2. From the left navigation menu, expanded the **Protection** section and selected **Authentication methods**.
3. Selected **Password protection** from the authentication policies menu.
4. Configured the **Custom smart lockout** parameters:
   * **Lockout threshold:** 5 *(Number of failed sign-in attempts allowed before the account locks)*
   * **Lockout duration in seconds:** 30 *(Time the account remains locked)*
   <p>
   <img src="https://imgur.com/6QkPycX.png" height="80%" width="80%"/>
   </p>

### Phase 2: Enforce Custom Banned Passwords
Implemented a tenant-wide banned password list to prevent users from utilizing easily guessable, company-specific terms.

1. Navigated to the **Custom banned password** section within the Password protection menu.
2. Toggled **Enforce custom list** to **Yes**.
3. Populated the custom banned password string with company-specific and predictable terms:
   * Wayne
   * Gotham
   * Justice
   * Kryptonite
4. Set the enforcement **Mode** to **Enforced**.
   <p>
   <img src="https://imgur.com/9WnY8uD.png" height="80%" width="80%"/>
   </p>
5. Selected **Save** to apply the security policies across the tenant.
6. Validated successful deployment via the confirmation banner.
   <p>
   <img src="https://imgur.com/rrfSKIM.png" height="80%" width="80%"/>
   </p>

---
*Disclaimer: This repository is for educational and portfolio demonstration purposes. No actual Kryptonians or Asgardians were harmed during the making of this lab.*
