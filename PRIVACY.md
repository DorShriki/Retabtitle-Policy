# Privacy Policy for Retabtile

**Effective Date:** June 21, 2025  
**Last Updated:** November 27, 2026

Retabtile is a browser extension that allows users to rename their browser tabs for better organization and focus. Your privacy is important to us, and we want you to understand how we handle your information.

---

## 1. Information We Do Not Collect

Retabtile **does not collect, store, or transmit** any personal information or sensitive user data.

- We do **not** access your browsing history
- We do **not** collect IP addresses or device information
- We do **not** track or monitor your usage
- We do **not** communicate with any external servers
- We do **not** read, collect, or modify the content of the web pages you visit (only the tab's title)
- We do **not** sell, share, or transfer any data to third parties

All functionality is handled **locally** in your browser session.

---

## 2. Storage

Retabtile uses the Chrome Extension `storage.session` API to store your custom tab titles **temporarily** during your current browser session. This data is:

- Stored locally on your machine
- Never synced to your Google account or sent anywhere
- Deleted automatically when you close the tab, clear the title, or close the browser
- Not accessible to websites you visit

---

## 3. Permissions

The extension requests the following minimal permissions:

- `activeTab`: To rename the currently active tab when the user clicks the extension
- `scripting`: To inject JavaScript to change the tab's title
- `storage`: To temporarily store tab titles within the session

In addition, the extension includes a small content script that runs on `http` and `https` pages. Its only job is to re-apply the custom title you set for that tab after the page reloads or navigates. It does not read page content, forms, cookies, or any other data.

These permissions are required solely for the functionality described above.

---

## 4. Contact

If you have any questions or concerns about this policy, feel free to contact the developer at:

**dorr62@gmail.com**

---

## 5. Changes to This Policy

This privacy policy may be updated from time to time. Any changes will be reflected on this page.

---

Thank you for using Retabtile. We respect your privacy!
