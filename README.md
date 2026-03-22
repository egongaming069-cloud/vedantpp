# 🏆 Free Fire Tournament Registration System

A lightweight, high-performance registration portal for Free Fire eSports tournaments. This project is a single-file solution designed for mobile and PC survivors.

## 🚀 Features
* **Modern Gaming UI:** Dark-themed interface with orange accents (Free Fire style).
* **Responsive Design:** Fully optimized for mobile players.
* **Google Sheets Integration:** Automatically saves IGN, Squad Name, and UID to your spreadsheet.
* **Zero Hosting Cost:** Can be hosted for free on GitHub Pages.

## 📂 File Structure
* `index.html`: The main website containing HTML, CSS (Tailwind), and JavaScript.
* `README.md`: Setup instructions (this file).

## 🛠️ Setup Instructions

### Step 1: Prepare the Database (Google Sheets)
1. Create a new **Google Sheet**.
2. Set headers in Row 1: `Timestamp`, `Squad Name`, `IGN`, `UID`.
3. Go to **Extensions > Apps Script** and paste this:
   ```javascript
   function doPost(e) {
     var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
     var data = JSON.parse(e.postData.contents);
     sheet.appendRow([new Date(), data.squad, data.ign, data.uid]);
     return ContentService.createTextOutput("Success").setMimeType(ContentService.MimeType.TEXT);
   }# vedantpp
