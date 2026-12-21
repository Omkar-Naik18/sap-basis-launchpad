# SAP Basis Launchpad

A lightweight, single-file dashboard and pocket reference built for day-to-day **SAP Basis** operations. It runs completely in the browser with no backend required—just open the link and start working.

## 🚀 Features

* **Instant SPC Ticket Launcher:** Paste one or multiple SPC ticket numbers to open them in bulk (`spc.ondemand.com/open?ticket=...`). Includes pop-up blocker fallback chips and recent history.
* **Quick SAP Note Launcher:** Jump straight to any SAP Note (`me.sap.com/notes/...`) in a single click.
* **Customizable Quick Launchpad:** Categorized T-code tiles with global search, plus the ability to add or delete your own custom tiles.
* **Knowledge Base & Reference:**
  * **T-Code Dictionary:** 40+ essential Basis transaction codes.
  * **Architecture & Command Prefixes:** Quick refreshers for daily troubleshooting.
  * **SLES Linux & SAP CLI:** Searchable, copy-ready command cards for `saptune`, `crm_mon`, `sapcontrol`, `hdbsql`, `R3trans`, `zypper`, and system health checks.
* **Built-in Quality of Life:** Dark/Light mode toggle and a live 24-hour IST clock.

## 🧭 How to Use

1. **Open the live link** hosted via GitHub Pages (bookmark it or pin it in your browser).
2. **Allow pop-ups** once for the site if you plan to launch multiple SPC tickets at the same time.
3. **Personalize your view:** Any custom tiles you add or recent tickets/notes you open are saved **locally in your own browser** (`localStorage`)—nothing is shared with other users or written back to this repository.
4. **Stay up to date:** Whenever the master `index.html` is updated here, simply refresh the page to get the latest version.

## 🔒 Privacy Note

This repository contains **no confidential customer data, SIDs, passwords, or internal server details**—only generic SAP T-codes, standard SLES commands, and public SAP portal entry URLs (which still require your own S-user / SSO login).