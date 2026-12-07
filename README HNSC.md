# Project 04: Home Network Security Checklist

A review of my own home Wi-Fi and devices, with a before and after checklist and evidence of the changes I made.

> **How to use this template:** Replace everything in `[square brackets]` and delete the *Example* rows once you have added your own. Rows marked *Example* show the style expected, not real results. Only record what you actually checked and changed on your own network.

> **Privacy:** Before uploading screenshots, blur or crop Wi-Fi passwords, full MAC addresses, serial numbers, public IP address and router admin credentials. Never commit passwords to GitHub.

## Contents

- [1. Scope and method](#1-scope-and-method)
- [2. Device inventory](#2-device-inventory)
- [3. Router security review](#3-router-security-review)
- [4. Updates and backups](#4-updates-and-backups)
- [5. Before and after checklist](#5-before-and-after-checklist)
- [6. Evidence](#6-evidence)
- [7. Remaining risks and next steps](#7-remaining-risks-and-next-steps)
- [8. Reflection](#8-reflection)
- [Appendix: how to gather the information](#appendix-how-to-gather-the-information)

---

## 1. Scope and method

| Item | Detail |
|---|---|
| Network reviewed | My own home Wi-Fi at `[city/country not needed]` |
| Router make and model | `[e.g. TP-Link Archer C6]` |
| Internet provider | `[optional]` |
| Date of "before" review | `[DD/MM/YYYY]` |
| Date of "after" review | `[DD/MM/YYYY]` |
| Method | Logged into the router admin page, checked each setting, listed connected devices, checked updates and backups, applied fixes, then re-checked |

I only reviewed equipment I own and the router I am authorised to manage.

---

## 2. Device inventory

List **every** device that connects to your network. Use the router's "connected devices" or "DHCP clients" page to find ones you forgot.

| # | Device | Type | Connection | OS / firmware | Owner | Known? | Notes |
|---|---|---|---|---|---|---|---|
| 1 | *Example:* Manju's laptop | Laptop | Wi-Fi 5 GHz | Windows 11 | Me | Yes | Auto-updates on |
| 2 | *Example:* Android phone | Phone | Wi-Fi | Android 14 | Me | Yes | Update pending |
| 3 | *Example:* Smart TV | IoT | Wi-Fi | Vendor firmware | Family | Yes | Never updated |
| 4 | `[device]` | `[type]` | `[Wi-Fi/LAN]` | `[version]` | `[who]` | `[Yes/No]` | `[notes]` |

**Unknown devices found:** `[number, and what you did about them]`

**Summary:** `[X]` devices in total, of which `[Y]` are IoT or smart devices and `[Z]` could not be identified at first.

---

## 3. Router security review

Check each setting in the router's admin page (usually `192.168.0.1` or `192.168.1.1`, or the address printed on the router label).

| # | Setting | Why it matters | Before | After |
|---|---|---|---|---|
| 1 | Router admin password | Default passwords (admin/admin) are widely known | `[Default / Changed]` | `[Strong, unique]` |
| 2 | Wi-Fi encryption | WPA2-AES or WPA3 protects traffic; WEP and open networks do not | `[e.g. WPA2]` | `[WPA3 or WPA2-AES]` |
| 3 | Wi-Fi password strength | Short or default passwords can be guessed or cracked | `[Weak / Default]` | `[Long passphrase]` |
| 4 | Network name (SSID) | Names showing your name, address or router model help attackers | `[e.g. TP-Link_A1B2]` | `[Neutral name]` |
| 5 | WPS | Push-button/PIN setup has known weaknesses | `[On / Off]` | `[Off]` |
| 6 | Remote management | Lets the admin page be reached from the internet | `[On / Off]` | `[Off]` |
| 7 | Router firmware | Old firmware may have known vulnerabilities | `[Version]` | `[Latest version]` |
| 8 | Guest network | Keeps visitors and smart devices away from your main devices | `[None / On]` | `[On, separate]` |
| 9 | UPnP | Can open ports automatically without you knowing | `[On / Off]` | `[Off if not needed]` |
| 10 | Port forwarding | Open ports expose devices to the internet | `[Rules listed]` | `[Unneeded rules removed]` |
| 11 | Firewall | Blocks unsolicited inbound traffic | `[On / Off]` | `[On]` |
| 12 | DNS settings | Unknown DNS servers can redirect you to fake sites | `[ISP / unknown]` | `[ISP or trusted DNS]` |
| 13 | Admin access method | HTTPS and local-only access are safer | `[HTTP / HTTPS]` | `[HTTPS if available]` |

If your router does not support a setting, write **"Not available"** and explain how you reduced the risk another way.

---

## 4. Updates and backups

### Updates

| Item | Before (version / date) | After | Auto-update on? |
|---|---|---|---|
| Router firmware | `[ ]` | `[ ]` | `[Y/N]` |
| Laptop / PC operating system | `[ ]` | `[ ]` | `[Y/N]` |
| Phone operating system | `[ ]` | `[ ]` | `[Y/N]` |
| Browser | `[ ]` | `[ ]` | `[Y/N]` |
| Antivirus / built-in protection | `[ ]` | `[ ]` | `[Y/N]` |
| Smart TV / IoT devices | `[ ]` | `[ ]` | `[Y/N]` |
| Key apps (e.g. messaging, banking) | `[ ]` | `[ ]` | `[Y/N]` |

### Backups

| Item | Before | After |
|---|---|---|
| What is backed up (documents, photos, etc.) | `[ ]` | `[ ]` |
| Where (cloud / external drive) | `[ ]` | `[ ]` |
| How often | `[ ]` | `[ ]` |
| Restore tested? | `[Yes/No]` | `[Yes/No, how]` |
| Router configuration saved? | `[Yes/No]` | `[Yes/No]` |

**Guideline used (3-2-1):** keep 3 copies of important data, on 2 different types of storage, with 1 copy off-site or in the cloud.

---

## 5. Before and after checklist

The main deliverable. Tick the state at each stage.

| # | Check | Before | After | Evidence (see section 6) |
|---|---|:---:|:---:|---|
| 1 | Router default admin password changed | ☐ | ☐ | E1 |
| 2 | Wi-Fi uses WPA2-AES or WPA3 | ☐ | ☐ | E2 |
| 3 | Wi-Fi password is long and unique | ☐ | ☐ | E2 |
| 4 | SSID does not reveal personal info | ☐ | ☐ | E2 |
| 5 | WPS turned off | ☐ | ☐ | E3 |
| 6 | Remote management turned off | ☐ | ☐ | E3 |
| 7 | Router firmware up to date | ☐ | ☐ | E4 |
| 8 | Guest network set up for visitors / IoT | ☐ | ☐ | E5 |
| 9 | UPnP off and unneeded port forwards removed | ☐ | ☐ | E3 |
| 10 | All connected devices identified | ☐ | ☐ | E6 |
| 11 | Unknown devices removed or blocked | ☐ | ☐ | E6 |
| 12 | Laptop and phone OS updated, auto-update on | ☐ | ☐ | E7 |
| 13 | Smart devices updated or isolated | ☐ | ☐ | E7 |
| 14 | Backups in place and restore tested | ☐ | ☐ | E8 |
| 15 | Router config backed up | ☐ | ☐ | E8 |

**Score:** Before `[ ] / 15` → After `[ ] / 15`

---

## 6. Evidence

Add screenshots to an `evidence/` folder in this repo and link them here. Show **before and after** for each item.

| ID | What it shows | Before | After |
|---|---|---|---|
| E1 | Admin password / login settings | `![](evidence/e1-before.png)` | `![](evidence/e1-after.png)` |
| E2 | Wi-Fi security mode and SSID (password hidden) | `![](evidence/e2-before.png)` | `![](evidence/e2-after.png)` |
| E3 | WPS, remote management, UPnP, port forwarding | `![](evidence/e3-before.png)` | `![](evidence/e3-after.png)` |
| E4 | Router firmware version page | `![](evidence/e4-before.png)` | `![](evidence/e4-after.png)` |
| E5 | Guest network settings | `![](evidence/e5-before.png)` | `![](evidence/e5-after.png)` |
| E6 | Connected devices list | `![](evidence/e6-before.png)` | `![](evidence/e6-after.png)` |
| E7 | Update screens (laptop, phone) | `![](evidence/e7-before.png)` | `![](evidence/e7-after.png)` |
| E8 | Backup settings / last backup status | `![](evidence/e8-before.png)` | `![](evidence/e8-after.png)` |

**Redaction check before upload:** ☐ passwords ☐ full MAC addresses ☐ serial numbers ☐ public IP ☐ account emails

---

## 7. Remaining risks and next steps

| Risk | Why I could not fix it | Plan |
|---|---|---|
| `[e.g. Smart TV has no updates]` | `[Vendor stopped support]` | `[Put on guest network]` |
| `[ ]` | `[ ]` | `[ ]` |

Planned follow-up: `[e.g. recheck firmware monthly, review connected devices every 3 months]`

---

## 8. Reflection

`[Write 4-6 sentences in your own words. Suggested prompts:]`

- What was the most surprising thing I found?
- Which single change reduced risk the most?
- Which settings were hard to find or understand, and why might that matter for non-technical users?
- What habits will I keep (for example, regular update checks and a review of connected devices)?

---

## Appendix: how to gather the information

### Find your router's admin page
1. Check the label on the router for the address, username and default password.
2. Or on Windows run `ipconfig` and look for **Default Gateway**. On macOS or Linux, check network settings or run `ip route`.
3. Type that address (often `192.168.0.1` or `192.168.1.1`) into your browser.

### List connected devices
- In the router: **Connected devices / DHCP clients / Device list**.
- Cross-check by turning devices off one by one, or by matching names and MAC addresses to your devices.
- Check your phone's Wi-Fi settings for each device's MAC address if a name is unclear. Newer phones may use a private/random MAC per network.

### Check updates
- **Windows:** Settings → Windows Update
- **macOS:** System Settings → General → Software Update
- **Android:** Settings → System → Software update
- **iPhone:** Settings → General → Software Update
- **Router:** admin page → Firmware / System / Administration

### Take good evidence
- Capture a screenshot **before changing anything**, then another after.
- Include the page title or setting name, and the date visible if possible.
- Name files clearly, e.g. `e2-before.png`, `e2-after.png`.

### Safety tips while changing settings
- Write down the old settings before you change them.
- Changing the Wi-Fi name or password disconnects all devices, so be ready to reconnect them.
- If you get locked out, most routers can be factory-reset with the reset button, but that erases all settings, so back up the config first if possible.
- Do not test or scan any network other than your own.

---

## References

- NCSC (UK), *Securing your home network* and *Smart devices* guidance
- CISA, *Securing Your Home Network*
- Your router manufacturer's support pages for firmware and settings
