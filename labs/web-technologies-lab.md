# Web Technologies Lab

- **Course:** BCA — 2nd Semester (Mewar University)
- **Faculty:** Ms. Pratiksha Gaur
- **Schedule:**
  - **Group 1:** Monday, Period 1–2 (09:30 – 11:10) — Room MB-138
  - **Group 2:** Saturday, Period 1–2 (09:30 – 11:10) — Room MB-138
- **Related Theory:** [Web Technologies](../subjects/web-technologies.md)

---

## 🧪 Lab Experiments / Programs Log

| Exp # | Date | Aim / Title | Status |
|-------|------|-------------|--------|
| 1 | 2026-12-28 | Study of Internet Browser Components, Address Bar, Bookmarks, Downloads, Inspect (DevTools), and Link/Image URLs | ✅ Completed |

---

### Experiment 1 — Internet Browser & Its Components (2026-12-28)

**Aim:** To understand an Internet Browser, its core UI components, and practical operations like bookmarking, downloading, inspecting elements, and copying/sharing page & image links.

#### 1. What is an Internet Browser?
An **Internet Browser** (or **Web Browser**) is a software application used to access, retrieve, and display information (web pages, images, videos, files) from the World Wide Web using protocols like **HTTP/HTTPS**.  
*Examples:* Google Chrome, Mozilla Firefox, Microsoft Edge, Safari, Brave.

#### 2. Key Components of a Web Browser
- **Title Bar / Tab Bar:** Displays open web pages as tabs so multiple pages can be viewed in one window (`Ctrl + T` new tab, `Ctrl + W` close tab).
- **Address Bar (URL Bar / Omnibox):** The text box at the top where you type a website's **URL (Uniform Resource Locator)** or search query. It also shows the **security status** (e.g., padlock icon for HTTPS).
- **Navigation Controls:**
  - **Back (`←`) / Forward (`→`):** Move between previously visited pages in the current tab.
  - **Reload / Refresh (`↻` or `F5` / `Ctrl + R`):** Re-fetches the current page from the server.
  - **Home:** Opens the configured start/home page.
- **Bookmark Bar & Star Icon (`☆`):** Quick-access bar and button to save favorite or frequently used URLs.
- **Viewport (Display / Rendering Area):** The main window area where the browser's rendering engine (e.g., Blink, Gecko) draws the HTML, CSS, and JavaScript of the webpage.
- **Downloads Manager (`Ctrl + J`):** Tracks files being downloaded from the internet, shows progress, pause/resume options, and the saved folder location.
- **Extensions / Settings Menu (`⋮` or `☰`):** Houses browser settings, history (`Ctrl + H`), incognito/private mode (`Ctrl + Shift + N`), and add-ons.
- **Developer Tools / Inspect (`F12` or `Ctrl + Shift + I`):** Built-in toolkit to view and debug a webpage's HTML, CSS, JavaScript, and network requests.

#### 3. Definitions & How-To Operations

1. **Address (URL — Uniform Resource Locator):**
   - **Definition:** A URL is the unique web address of a resource on the internet (e.g., `https://www.example.com/notes/page.html`).
   - **Parts of a URL:** `Protocol (https://)` + `Domain Name (www.example.com)` + `Path (/notes/page.html)`.

2. **Bookmarking:**
   - **Definition:** Saving a webpage's URL inside the browser so you can revisit it in one click without re-typing the address.
   - **How to Bookmark:** Click the **Star (`☆`)** icon in the Address Bar or press `Ctrl + D`, choose a name/folder (e.g., *Bookmarks Bar*), and click **Done**.

3. **Downloading Files:**
   - **Definition:** Transferring a copy of a file (PDF, image, software, zip) from a remote web server to your local device's storage.
   - **How to Download:** Click a download link/button on a site, or right-click an image/link → **Save image as...** / **Save link as...**. Press `Ctrl + J` to view downloaded files.

4. **Inspect (Inspect Element / DevTools):**
   - **Definition:** A built-in browser feature that lets you view and temporarily edit the underlying **HTML structure** and **CSS styles** of any element on a webpage, view console errors, and monitor network traffic.
   - **How to Inspect:** Right-click anywhere on a webpage → click **Inspect** (or press `F12` / `Ctrl + Shift + I`).
   - **Key DevTools Tabs:**
     - **Elements:** Shows live HTML DOM and CSS rules.
     - **Console:** Runs JavaScript and displays errors/logs.
     - **Network:** Shows all files (HTML, CSS, JS, images) loaded by the page and their status codes (e.g., `200 OK`, `404 Not Found`).

5. **Copy Link Address vs. Image Link (Copy Image Address):**
   - **Copy Link Address:** Right-click on any clickable hyperlink (`<a>` tag) → **Copy link address**. This copies the destination URL that the link points to (e.g., `https://example.com/about`), which you can paste and send to someone.
   - **Copy Image Address (Image Link):** Right-click directly on an image (`<img>` tag) → **Copy image address** (in Chrome/Edge) or **Copy image link** (in Firefox). This copies the direct URL of the image file itself (from its `src` attribute, e.g., `https://example.com/images/logo.png`).
   - **Difference:** *Copy link address* copies where a link goes; *Copy image address* copies the exact source URL of the image so anyone opening it sees only that image (or you can use it in `<img src="...">`).

---

## 🎤 Viva Questions & Practical Exam Prep
1. **What is a Web Browser? Name any four browsers.**
   - A software application to access and display web pages from the World Wide Web (e.g., Chrome, Firefox, Edge, Safari).
2. **What is the full form of URL? What does the Address Bar do?**
   - Uniform Resource Locator; the Address Bar lets users enter a URL or search query and displays the current page's address and HTTPS security status.
3. **What is the shortcut key for Bookmarking, Downloads, History, and Inspect?**
   - Bookmark: `Ctrl + D` | Downloads: `Ctrl + J` | History: `Ctrl + H` | Inspect/DevTools: `F12` or `Ctrl + Shift + I`.
4. **If you change text or CSS using Inspect Element, does it change the website permanently for everyone?**
   - No, it only modifies the local copy loaded in your browser temporarily; refreshing (`F5`) restores the original page from the server.
5. **What is the difference between "Copy link address" and "Copy image address"?**
   - "Copy link address" copies the target URL of a hyperlink (`<a href="...">`), while "Copy image address" copies the direct source URL of an image (`<img src="...">`).
6. **What happens if you click "Save image as..." vs "Copy image address"?**
   - "Save image as..." downloads the image file to your computer, whereas "Copy image address" only copies its online URL to the clipboard.

