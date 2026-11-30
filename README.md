# TTD Form Helper — how to use it

TTD Form Helper is a free browser extension that types your saved details into the
official TTD (Tirumala Tirupati Devasthanams) booking forms: Darshan (pilgrim
details), Srivari Seva, Srivari Seva (Group), Srivani and Senior Citizen.

- Your details are saved **only in your own browser**. There is no server, no
  account and no analytics.
- It works only on `tirupatibalaji.ap.gov.in` and `ttdevasthanams.ap.gov.in`.
- It **never** gets past CAPTCHA, OTP or payment for you, and never makes the
  final booking by itself. You still log in, pick slots and pay on TTD's site.
- It is an independent tool, not made or endorsed by TTD.

Technical details (security design, packaging, version history) are in
[`ttd-form-helper/README.md`](ttd-form-helper/README.md).

---

## 1. Install

### Chrome, Edge, Brave or Opera (Chrome / Edge 114 or newer)

1. Download `TTD-Form-Helper-v1.4.12-chrome-edge-brave-opera-unpacked.zip` from
   this repository and unzip it. You get a folder named `TTD-Form-Helper-v1.4.12`.
2. Open `chrome://extensions` (Edge: `edge://extensions`).
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and choose the `TTD-Form-Helper-v1.4.12` folder.
5. Pin the TTD Form Helper icon to the toolbar so it's easy to reach.

Keep the unzipped folder where it is: the browser loads the extension from it.

### Firefox (128 or newer)

1. Download `TTD-Form-Helper-v1.4.12-firefox-unpacked.zip` and unzip it.
2. Open `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on…** and choose `manifest.json` inside the
   unzipped folder.

Firefox removes temporary add-ons when it restarts, so repeat step 3 after each
restart.

### Updating to a new version

Download the new zip, unzip it, and on `chrome://extensions` either click the
reload ↻ button on the extension (if you replaced the old folder's files) or
remove the old one and load the new folder. Your saved details stay in the
browser either way, but take a backup first (see [Backup](#7-backup-and-moving-to-another-computer)).

---

## 2. Open the side panel

Click the toolbar icon. The extension opens as a **side panel** that stays open
while you click around TTD's site or copy details from elsewhere. Drag its inner
edge to make it wider. Click the icon again, or ✕, to close it.

The header has:
- 🔒 lock (only when encryption is on, see [Security](#8-security-optional-passphrase)),
- 🌙 / ☀️ dark or light theme,
- ⚙️ Settings.

The panel has five tabs: **🛕 Pilgrim Booking**, **🙏 Srivari Seva**,
**👥 Seva (Group)**, **🪔 Srivani** and **👴 Senior Citizen**. Drag the tabs to
reorder them; hide the ones you don't use in Settings → Tabs & display.

---

## 3. Save your pilgrims

1. Open the **🛕 Pilgrim Booking** tab.
2. Fill in the form for each person (name as on ID, age, gender, ID type and
   number, and passport / visa details for passport holders) and add them. Up to
   6 pilgrims per booking.
3. Fill in **Contact details for the booking** (email, city, state, country,
   PIN, gothram) on at least one pilgrim. TTD asks for contact details once per
   booking; the first pilgrim who has them is used.

The extension checks details before they reach TTD, so mistakes show up here
instead of as a rejected booking:
- Aadhaar: 12 digits, and must pass Aadhaar's own checksum (catches typos).
- Mobile: 10 digits starting with 6, 7, 8 or 9. PIN code: 6 digits.
- Dates: `DD/MM/YYYY`. Date of birth is checked against age; an expired visa is
  flagged.

A card marked **1 issue** (or more) has something to fix; **Ready** means it's
complete. Hard errors block filling until fixed.

Everyone you add is also kept in **Saved Pilgrims** (Settings → Saved Pilgrims),
your master list. Use **👨‍👩‍👧 Add from Saved Pilgrims** in the panel to put
someone back on a booking later.

### Sets: save a group you book together

In Settings → **Pilgrim Sets**, type a name (for example "Family") and click
**Create a set**, then tap the members to include them (selected ones show ✓).
In the panel, **🗂️ Load a saved set** replaces the booking list with that set in
one click.

### Import a list from a spreadsheet

Settings → Saved Pilgrims → **📄 Pilgrims & sets as CSV** imports or exports a
CSV file. It uses the same columns as other TTD autofill tools, so a list from
one of them can be brought straight in.

---

## 4. Fill a TTD booking form

1. Log in on TTD's site and go to the booking step that asks for pilgrim details
   (or the Seva / Srivani form).
2. A round **⚡** button appears at the bottom right of the page. Click it, or
   press **Alt+A** (**Option+A** on a Mac).
3. The extension works out which form it is and fills it. Each field flashes
   green as it's filled.
4. Check the result: every field on the page gets a **green** ring if it has a
   value and a **red** ring if it's still blank, with a summary such as
   "Self-QC: 4/5 fields filled". Fix anything red by hand.
5. Continue on TTD's site as normal: CAPTCHA, OTP, slot and payment are yours.

More options: click the small **▾** on the ⚡ button, or right-click it:
- Fill all (empty rows) / Fill all (overwrite) — **Alt+Shift+A** also overwrites
- Fill next empty pilgrim
- Fill contact only
- Fill all & Continue
- Load one of your saved sets
- Undo / clear filled fields

The same actions are in the panel's Pilgrim Booking tab: **⚡ Fill all**,
**① Next**, **⏭️ Continue** and **🧹 Clear**.

You can drag the ⚡ button or any message anywhere on the page. In Settings →
Tabs & display → **On-page button & messages** you can pin it to a corner, hide
it (Alt+A still works), or turn the messages off.

**Pasting:** TTD's pages often block paste. The extension lets you paste into
their text fields and tidies the text for the field (for example
`1234 5678 9012` becomes 12 digits, and `+91` is dropped from a mobile number).
Switch this off in the same Settings card if you prefer.

---

## 5. Other booking types

### 🙏 Srivari Seva (one volunteer)

Fill in the volunteer's details and uploads in the **Srivari Seva** tab and click
**💾 Save Sevak Data**. On TTD's Seva form, click **⚡ Apply to Form** in the
panel, or the ⚡ button on the page.

### 👥 Seva (Group)

Add the team leader and each member (**➕ Add Member**). Details save as you
type. **📋 Copy Address to All Members** saves retyping a shared address. On
TTD's page, choose the member number and click **⚡ Fill This Member**, or pick
the member from the ⚡ button's menu.

### 🪔 Srivani

Add up to 9 people with **Add Person** (name as on ID, ID type and number). On
TTD's Srivani page, click **⚡ Fill Srivani Details**.

### 👴 Senior Citizen

1. In the 🛕 Pilgrim tab, put the **senior citizen first** (65 or older) and
   their spouse second, if travelling. This category takes 2 people; only the
   first two are filled.
2. In the 👴 Senior Citizen tab, click **📎 Choose PDF / PNG…** and pick the
   senior citizen's Aadhaar as a **PDF, PNG or JPEG of at most 1 MB**.
3. On TTD's Senior Citizen page, click **👴 Fill senior citizen + spouse, attach
   age proof**. The file is attached to the page's Upload Document field.

The tab warns you before filling if the first pilgrim is under the required age,
too many people are booked, or no age proof is saved.

---

## 6. Settings

Open with ⚙️ in the panel.

| Section | What it's for |
|---|---|
| Saved Pilgrims | Your master list of people; CSV import / export |
| Pilgrim Sets | Named groups you can load in one click |
| Tabs & display | Theme, language (English, हिन्दी, ಕನ್ನಡ, മലയാളം, தமிழ், తెలుగు), tab order, on-page button and messages |
| Backup & Restore | Export or import everything as a file |
| Security | Optional passphrase encryption |
| Privacy & About | What the extension does and doesn't do; delete all data |

---

## 7. Backup and moving to another computer

Settings → **Backup & Restore** → **⬇ Export backup** downloads a file with your
saved pilgrims, sets and preferences. Passphrase protection is on by default.
Keep it on: the file contains Aadhaar and passport numbers.

To restore, choose **Import** and pick the file. **Merge** adds to what's there;
**Replace** overwrites it.

---

## 8. Security (optional passphrase)

By default your details are stored unencrypted in this browser. If others use
this computer, turn on encryption in Settings → **Security**. You then enter the
passphrase once per browser session; 🔒 in the panel locks it again.

**There is no way to reset or recover the passphrase.** If you forget it, the
saved data can only be deleted, so keep a backup.

---

## 9. Troubleshooting

| Problem | What to do |
|---|---|
| No ⚡ button on the TTD page | Make sure you're on `tirupatibalaji.ap.gov.in` or `ttdevasthanams.ap.gov.in` and on a form step, then refresh the page. Check it isn't set to Hidden in Settings → Tabs & display. |
| "Extension was reloaded — refresh this TTD page" | You reloaded or updated the extension. Refresh the TTD tab. |
| "Your data is locked" | Encryption is on. Open the panel and enter your passphrase. |
| Some fields stay red after filling | TTD's form may have changed, or that detail isn't saved. Fill those by hand; the rest is still filled. |
| A fill won't start and lists problems | Open the panel; the "Fix these before filling" box and the card marked with an issue say what's wrong. |
| Firefox lost the extension | Temporary add-ons are removed on restart. Load it again from `about:debugging`. |

---

## Privacy in short

- Stored only in this browser's extension storage. Nothing is uploaded, synced
  or shared by the extension.
- Your details go to TTD only when you fill their form, the same as typing them
  yourself.
- The browser only lets the extension run on the two TTD sites above.
- Settings → Privacy & About → **Delete all extension data** wipes everything.
