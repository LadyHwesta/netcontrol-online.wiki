# User Guide

This guide walks through the main features of Ham Radio Net Tracker from the perspective of an operator running a net control session.

---

## Logging In
<img width="782" height="646" alt="A960F2A3-0673-42A8-8864-A7A4C545D219" src="https://github.com/user-attachments/assets/14107aee-ed4e-42a5-a6ce-262b12864866" />

Open the application in your browser and you will be presented with the login screen. Enter your **callsign or email address** and your password, then click **Sign In**.

If you are new to this instance, click the **Register** tab to request an account. Registration requires admin approval before you can log in — you will receive an email once your account has been activated.

> **Tip:** After logging in for the first time, check **Help → Changelog** to see what's new in the current version.

---

## My Nets
<img width="3326" height="1774" alt="2E872114-8DAE-41D5-85F0-2580AA4E6F46" src="https://github.com/user-attachments/assets/358afe50-9ec2-49bc-8fb9-20446f4e06bc" />

After logging in you land on the **My Nets** page. This is your home base — every net you have access to is listed here, showing the net name, frequency, and a brief description.

- **Open** — enter the net to manage sessions and check-ins
- **Edit** — change the net name, frequency, description, sharing settings, or DMR configuration
- **Delete** — permanently remove the net and all its sessions

Nets marked **Shared with all users** are visible to every registered operator on the instance, not just the net owner. Use the **+ New Net** button at the top to create a new net.

---

## Sessions & Schedule

Once you open a net you will see two tabs: **Sessions** and **Schedule**.

### Sessions tab

<img width="3330" height="1776" alt="D621BCBE-46AB-4632-81C8-41617F3C5CAA" src="https://github.com/user-attachments/assets/b9c4368a-4a44-48e1-9c66-c3f210817358" />

The sessions list shows every session logged for this net, with start time, end time, check-in count, and status (Live or Ended). From here you can:

- Click **Start New Session** to begin a new net session
- Click **Export All CSV** to download the complete check-in history for this net
- Click **History** to view attendance statistics and trends
- Click any session row to load it into the live panel below
- Click the rename icon (🔑) next to a session name to rename it
- Click **Delete** to permanently remove a session

### Schedule tab

<img width="1738" height="1564" alt="32DB1C8D-06EC-43FE-808F-04173918E3E7" src="https://github.com/user-attachments/assets/109db357-9572-446d-9e89-5eb7424e2ea0" />

The Schedule tab lets you define weekly recurring time slots for the net and manage who will be running net control.

**Adding a schedule:** Click **+ Add Schedule**, choose the day of the week and the time in UTC, and save. The schedule will then appear in the **Upcoming Net Control** list showing the next 8 weeks.

**Signing up for a slot:** Click **+ I'll Run Control** next to any upcoming date to volunteer yourself as net control for that session. Admins can also click **Assign** to designate any registered operator.

**Removing yourself:** If you are already signed up for a slot, click **Remove** to withdraw.

Operators who sign up for a slot receive a confirmation email with a `.ics` calendar attachment so they can add the net to their calendar app.

---

## Running a Live Session

<img width="3330" height="1776" alt="04645146-0A8E-43E9-8DBE-CE695740DE7D" src="https://github.com/user-attachments/assets/e0a560be-d7c0-48ce-9d61-bb979c2994a6" />

When a session is active, the live check-in panel appears below the session list. The session list is hidden while a session is running so you can focus on net control.

### Session header

At the top of the live panel you will see the session name and start time, along with three action buttons:

- **End Session** — closes the session. No further check-ins can be added after ending. A session summary is displayed automatically on close.
- **ICS-205** — generates a printable ICS-205 net log for the session
- **CSV** — downloads a spreadsheet of all check-ins for this session

### Clock bar

The clock bar displays three values at a glance:

| Display | Meaning |
|---------|---------|
| 🌙 Local time | Your browser's local time |
| 🌐 UTC time | Current UTC / Zulu time |
| ⏱ Elapsed | Time since the session started |

### Logging a check-in

![Check-in with FCC lookup](screenshots/checkin-lookup.png)

Enter a callsign in the **Callsign** field. The application will look up the callsign against the FCC database and local history and auto-fill the operator's name if found. The lookup result shows the operator's license class and state.

Fill in the remaining fields as needed:

| Field | Description |
|-------|-------------|
| **Callsign** | Full callsign or a suffix (e.g. `KOL` to find `KF7KOL`) |
| **Name** | Auto-filled from FCC lookup; edit if needed |
| **Signal** | Signal report (defaults to 59) |
| **Comments** | Optional note for this check-in |
| **Has Traffic** | Check if the station has traffic to pass |

Click **Check In** (or press Enter) to log the station. They will appear in the check-in list below.

You can also click **+ Remark** when a callsign is looked up to add a persistent note about that station that will appear on future lookups.

### Expected Stations

![Expected Stations panel](screenshots/expected-stations.png)

The **Expected Stations** panel helps you track regular attendees. Set the minimum number of check-ins and the look-back window (in weeks), then click **Load List**. The panel will show every station that has checked in at least that many times within that window.

From the list you can:
- Click **Check In** to quickly log a station without typing their callsign
- Click **Traffic** to pre-flag them as having traffic before they check in

This is particularly useful for large nets where you know most participants by callsign.

---

## Navigation

The sidebar on the left gives you access to all sections of the application:

| Link | Description |
|------|-------------|
| 📻 Net Control | Your nets and active sessions |
| 🔑 Admin | User management, branding, and email config (admins only) |
| 🪙 API Tokens | Create long-lived tokens for scripts and integrations |
| ❓ Help | Operating guide and changelog |
| 🐛 Report / Request | Submit a bug report or feature request to the administrator |
| 📡 Live Public Page ↗ | Opens the public-facing live view in a new tab |

---

## Live Public Page

The **Live Public Page** (`/live`) is an unauthenticated page that anyone can view — no login required. It shows all currently active nets and their real-time check-in rosters. Share this URL with club members or post it on your club website so observers can follow along without needing an account.

---

## Tips

- **Suffix search:** In the callsign field, typing just the suffix (e.g. `KOL`) will find matching callsigns from your check-in history, saving time for regulars.
- **Keyboard shortcut:** Press `/` anywhere on the session page to jump the cursor directly to the callsign field.
- **Renaming sessions:** Click the rename icon next to any session name to give it a descriptive title (e.g. `Monday Night Net — Aug 18`).
- **Traffic tracking:** Stations flagged with traffic show a banner at the top of the check-in list. Click the station's traffic indicator to mark their traffic as passed.
