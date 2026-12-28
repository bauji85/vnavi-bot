# 🌿 VNavi Bot (`@vnavi_bot`)

**A free, lightweight, global Telegram Mini App & Web Directory for Vegan, Whole-Food Plant-Based (WFPB), Oil-Free, and customizable Pure-Veg dining.**

Built by a plant-based chef for travelers and diners with selective dietary preferences, **VNavi Bot** helps people find reliable plant-based meals anywhere—from dedicated 100% vegan cafés and WFPB / zero-oil kitchens to hotel restaurants, Vaishno dhabas, roadside pure-veg stops willing to customize without dairy/ghee/oil, and unmapped highway dhabas not yet visible on Google Maps.

---

## ✨ Key Features

* **🥗 Whole-Food Plant-Based (WFPB) & Oil-Free Support:** Dedicated menu dropdown categories (`Whole-Food Plant-Based (WFPB)` and `Oil-Free / Zero-Oil Kitchen`), a 1-tap **WFPB / Oil-Free Only** filter, and oil-free preparation tags when logging outlets.
* **⚡ Interactive Telegram Chat Shortcuts:**
  * **Instant Keyword Search:** Type `food + location` straight into `@vnavi_bot` chat (e.g., `wfpb delhi`, `oilfree gurugram`, `vegan ggn`, `vaishno shimla`, `dhaba manali`, `bakery noida`) and tap the returned button to jump directly to filtered results—zero typing inside the app.
  * **Slash Commands:** `/start`, `/wfpb`, `/search`, `/near`, `/add`, `/guide`, `/manual`, `/help`, `/closed`, `/share`.
* **🔍 Clean Tabular Directory & Live Map Cross-Checks:** Search by city, area, highway, outlet category, or keyword—or tap **📍 Use My Location**—to view ratings, timings, landmarks, tap-to-call numbers, **Go-To Person** for menu modifications, and 1-tap **Google Maps & Reviews** and **Apple Maps** links.
* **📍 Built for Unmapped Roadside & Highway Dhabas:** Pin your live GPS coordinates and add the nearest Google Maps landmark so fellow travelers can navigate to highway stops that aren't listed on Google Maps yet.
* **🔴 Real-Time "Closed / Outdated" Alerts:** Any traveler can tap **⚠️ Report Closed** to display a bold red warning immediately at the top of that outlet on the very next search—without erasing the master database entry.
* **🎙️ Voice-to-Text Assistant (Zero Audio Stored):** Dictate long, unlimited staff interaction notes using speech-to-text; voice converts straight to plain text and is never recorded or saved.
* **🌐 Multilingual & Built-In User Guide:** Supports 19+ Indian and global languages with on-demand translation for both dining notes and the built-in **`📖 Guide`** tab.
* **📱 Mobile-Ready & Privacy-First:** Ultra-lightweight text-only design (~85 KB), iPhone scroll-lock (`disableVerticalSwipes`) + floating `⬆️ Top` button, Telegram `CloudStorage` session sync, and **zero personal user data** (no names, usernames, IDs, or voice files) stored in the database.

---

## 💬 Telegram Chat Shortcuts Cheat Sheet

| Command | Action |
| :--- | :--- |
| `/start` | Welcome note with quick-launch buttons |
| `/wfpb` | Open Whole-Food Plant-Based (WFPB) & Oil-Free filter |
| `/search` | Quick city & cuisine launch shortcuts |
| `/near` | Auto-detect your current GPS location |
| `/add` | Jump straight to the Add Outlet / Experience form |
| `/guide` or `/manual` | Open the built-in step-by-step User Guide |
| `/help` | View all slash commands & instant search keywords |
| `/closed` | Report a permanently closed or outdated outlet |
| `/share` | Get shareable links for Telegram, WhatsApp & social media |

**Sample Instant Chat Searches:**
`wfpb delhi` • `oilfree gurugram` • `vegan ggn` • `vaishno shimla` • `dhaba nh-44` • `bakery noida` • `jain jaipur` • `dal oil delhi`

---

## 🏗️ Zero-Cost Architecture

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Frontend (Telegram Mini App + Web)** | Single-file `index.html` hosted on **GitHub Pages** | Responsive table UI, WFPB/Oil-Free filters, GPS pinning, voice-to-text, built-in Guide |
| **Backend, Translator & Chat Bot** | **Google Apps Script** | Strictly append-only API, `LanguageApp` translation, and Telegram Webhook handler |
| **Database** | Private **Google Sheets** (`Verified_Directory`, `Submissions_Log`, `Status_Reports`, `ROR_History`) | Read-only master directory + append-only staging logs so no user can overwrite or delete records |

---

## 🔒 Privacy & Data Safety

1. **Append-Only Database Protection:** Public submissions and closed reports are strictly appended to separate log tabs (`Submissions_Log` and `Status_Reports`) and never overwrite or erase rows in `Verified_Directory`.
2. **Anonymous by Design:** VNavi Bot does not store Telegram usernames, user IDs, phone numbers, photos, or audio recordings.
3. **100% Free & Openly Shareable:** Share via `https://t.me/vnavi_bot` on Telegram or via the GitHub Pages URL on any iPhone or Android browser.

---

## ⚖️ Disclaimer & Privacy Notice

* **Community-Sourced Information:** VNavi Bot is a free, volunteer-run directory built from publicly available business information and community dining experiences. Menus, chefs, cooking oils, timings, and operational status can change without notice.
* **Dietary & Allergy Responsibility:** Always verify ingredients, cooking fats (ghee, butter, dairy, oil), and cross-contamination directly with the restaurant or kitchen staff before ordering—especially if you have food allergies or strict dietary requirements. VNavi Bot and its contributors cannot guarantee the accuracy of any listing or meal preparation.
* **Business Contacts & Instant Removal:** Contact numbers listed are intended strictly for publicly available business, restaurant, or official ordering lines—not private personal numbers. If your name, business, or phone number appears here and you would like it edited or removed immediately, please tap **⚠️ Report / Remove** or use the **💡 Suggest** tab inside the app and it will be removed promptly.
* **User Privacy:** VNavi Bot does not collect or store user names, Telegram IDs, photos, or voice recordings.
