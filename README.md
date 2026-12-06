# CIN & LLPIN Checker

Paste a list of Indian company IDs and see what each one means, instantly.

**Live page:** https://ishaanchowdhury1.github.io/filesure-cin-checker/

Built for CAs, lawyers and business owners who need to check many CINs and LLPINs at once. Paste one per line, straight from Excel, an email or a PDF. Messy spacing, small letters and labels like "CIN:" are cleaned up automatically.

## What it tells you

For every number:

- **Valid or not.** If it's wrong, it says exactly what is wrong and where (for example, "Positions 9–12: the letter O may need to be a zero").
- **Company or LLP**
- **Listed or unlisted**
- **State**
- **Year of incorporation**
- **Company type** (public, private, One Person Company, government company, Section 8, and more)

It also:

- highlights the wrong part of the CIN in red
- spots duplicates in the list
- gives a "Valid, but check" warning for numbers that are allowed but unusual (for example, a One Person Company dated before 2013)
- recognises FCRNs (foreign company numbers) instead of just calling them invalid
- lets you filter results, copy the table, or download a CSV
- handles long lists (500+ lines) and works on phones

## How a CIN is built

A CIN has 21 characters. Example: `L17110MH1973PLC019786`

| Part | Positions | Example | Meaning |
|---|---|---|---|
| Listing status | 1 | `L` | L = listed, U = unlisted |
| Industry code | 2–6 | `17110` | Industry (NIC code) |
| State | 7–8 | `MH` | State where the company is registered |
| Year | 9–12 | `1973` | Year of incorporation |
| Company type | 13–15 | `PLC` | PLC, PTC, OPC, GOI, SGC, NPL, … |
| Registration number | 16–21 | `019786` | Number given by the Registrar of Companies (ROC) |

An **LLPIN** is shorter: 3 letters, a hyphen, then 4 digits (for example `AAB-1234`). It does not contain a state, year or listing status, so the page shows "Not in ID" for those fields.

## Tech

- A single `index.html` file: plain HTML, CSS and JavaScript, with no frameworks and no build step
- Everything runs in the browser, so no data is sent anywhere
- Hosted on GitHub Pages

### How the code works

1. `tidy()` cleans what the user pasted (spaces, quotes, labels, long dashes, small letters).
2. `detectKind()` decides whether it's a CIN, an LLPIN or an FCRN.
3. `checkCIN()` / `checkLLPIN()` check each part and build clear error messages.
4. `checkAll()` runs every line and marks duplicates.
5. `render()` draws the summary tiles and the results table.

## Run it locally

Download `index.html` and open it in any browser.

---

Made by Ishaan Chowdhury for the FileSure Tech Support and Operations Internship assignment.
