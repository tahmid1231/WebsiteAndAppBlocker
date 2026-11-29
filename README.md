# Website and App Blocker

[![License](https://img.shields.io/github/license/MohammedTsmu/WebsiteAndAppBlocker)](https://github.com/MohammedTsmu/WebsiteAndAppBlocker/blob/master/LICENSE.txt)
[![Issues](https://img.shields.io/github/issues/MohammedTsmu/WebsiteAndAppBlocker)](https://github.com/MohammedTsmu/WebsiteAndAppBlocker/issues)
[![Stars](https://img.shields.io/github/stars/MohammedTsmu/WebsiteAndAppBlocker?style=social)](https://github.com/MohammedTsmu/WebsiteAndAppBlocker/stargazers)

## Overview

**Website and App Blocker** is an open-source application designed to help users manage and restrict access to specific websites and applications during designated study hours. This tool is ideal for students and professionals seeking to enhance productivity by minimizing distractions.

## Features

- **Block Websites:** Prevent access to distracting websites by modifying the system's hosts file.
- **Block Applications:** Automatically terminate specified applications during study periods.
- **Always-on blocking:** Website and application blocking stays active 24 hours a day, every day.
- **Permanent adult-content protection:** Automatically download, validate, cache, and enforce a maintained adult-domain list through the Windows hosts file with no in-app opt-out.
- **Permanent SafeSearch:** Lock Google to Filter, Bing to Strict, and DuckDuckGo to Safe mode across Chrome, Edge, Firefox, and private browsing.
- **YouTube Shorts blocking:** Block YouTube Shorts routes in Chrome, Edge, Firefox, and private browsing while keeping normal YouTube videos available.
- **Authentication:** Secure access to settings and unblocking features with password protection.
- **System Tray Integration:** Minimize the application to the system tray for unobtrusive operation.
- **Challenge Verification:** Ensure intentional unblocking actions through challenge prompts.
- **User-Friendly Interface:** Easy-to-navigate UI for managing blocked items and settings.

## Screenshots

![Main Window](screenshots/main_window.png)

*Main interface for managing blocked websites and applications block list. 👆*

![App Block Window](screenshots/app_block.png)

*App block section.👆*

![About Window](screenshots/about.png)

*Information about the application.👆*


## Installation

1. **Download the Latest Release:**
   - Visit the [Releases](https://github.com/MohammedTsmu/WebsiteAndAppBlocker/releases) page.
   - Download the installer version.

2. **Run the Installer:**
   - Execute the downloaded installer and follow the on-screen instructions.
   - Ensure you have administrative privileges as the application modifies system files.

3. **Launch the Application:**
   - After installation, launch **Website and App Blocker** from the Start Menu or Desktop shortcut.

## Usage

1. **Initial Setup:**
   - On the first run, you'll be prompted to log in. Since no password is set initially, simply click **Login** to access the main window.

2. **Setting a Password:**
   - Navigate to the **Settings** tab.
   - Enter a new password and confirm it.
   - Click **Set Password** to secure the application.

3. **Blocking Websites:**
   - In the **Websites** section, enter the URL of the website you wish to block in this structure (example.com).
   - Click **Block Website** to add it to the blocked list.

4. **Blocking Applications:**
   - In the **Applications** section, select from the app list after refresh it or enter the name of the application executable (e.g., `chrome.exe`).
   - Click **Block Application** to add it to the blocked list.

5. **Permanent adult-content protection:**
   - The subscription is enabled automatically when the application starts.
   - Open the **Subscriptions** tab and select **Refresh Now** to check for an updated list manually.
   - The last valid list is cached locally and remains enforced without an internet connection.
   - There is no in-app control for disabling this protection.

6. **Permanent SafeSearch:**
   - Google Search is locked to Filter mode, Bing to Strict, and DuckDuckGo to Safe mode.
   - Enforcement uses both Windows hosts mappings and mandatory browser policies.
   - Chrome, Edge, Firefox, and their private/incognito windows inherit the restriction.
   - Browser-controlled DNS-over-HTTPS is disabled to protect the system-level mappings.
   - YouTube Restricted Mode is not enabled; normal videos remain available.
   - YouTube Shorts routes are permanently blocked by mandatory browser URL policies.

7. **Unblocking Items:**
   - To unblock a website or application, select it from the blocked list and click the **Unblock** button.
   - You'll be prompted to authenticate and complete a challenge before the item is unblocked.
   - This secures the challenge of modifying students' poor behaviors by helping them forget about distracting websites.

8. **System Tray Operations:**
   - Minimize the application to the system tray.
   - Right-click the tray icon to access options like **Open** or **Exit**.
   - The app refuses to close while always-on blocking is active, so blocked websites and applications remain enforced continuously.

## Contributing

Contributions are welcome! If you'd like to improve **Website and App Blocker**, please follow these steps:

1. **Fork the Repository:**
   - Click the **Fork** button at the top-right corner of the repository page.

2. **Clone the Forked Repository:**
   ```bash
   git clone https://github.com/MohammedTsmu/WebsiteAndAppBlocker.git
   

License
© 2023 Dr. Mohammed Studio. All rights reserved.
Distribution or modification under the AGPL-3.0 License is allowed.
