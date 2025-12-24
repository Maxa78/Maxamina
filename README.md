# Football Team Announcement Website

This is a simple, one-page website for posting announcements for your football team. It was created to be hosted for free using GitHub Pages.

---

## **IMPORTANT: Privacy and Security Warning**

This website, once published, is **publicly accessible to anyone on the internet**.

- **DO NOT post sensitive personal or financial information.**
- Avoid using full names if possible.
- Never post contact details, addresses, or specific payment information tied to individuals.
- Use this site for general announcements only (e.g., "Team fees are due," not "John S. owes $50").

---

## How to Edit Your Website

You can easily update the website content by editing the `index.html` file.

1.  Open the `index.html` file in any text editor (or directly on GitHub).
2.  Find the text you want to change (e.g., the date for the next training session).
3.  Replace the placeholder text with your new information.
4.  Save the file.
5.  If you are editing on your computer, you will need to "commit" and "push" the changes back to your GitHub repository for the live website to update.

---

## How to Publish Your Website to GitHub

Follow these steps to get your site live.

1.  **Create a new GitHub Repository:**
    *   Go to your GitHub account.
    *   Create a **new public repository**. Name it whatever you like (e.g., `football-announcements`).
    *   **Do not** initialize it with a README or any other files. It must be empty.

2.  **Get Your Repository's URL:**
    *   On your new repository's page, click the "Code" button and copy the HTTPS URL. It will look like this: `https://github.com/YourUsername/repository-name.git`.

3.  **Connect and Push from the Command Line:**
    *   You will need to run the two commands provided by the Gemini CLI after this setup is complete. They will link this local folder to your GitHub repository and push the files.

4.  **Enable GitHub Pages:**
    *   In your new repository on GitHub, go to **Settings** > **Pages**.
    *   Under "Build and deployment", set the **Source** to **Deploy from a branch**.
    *   Under "Branch", select `main` and keep the folder as `/ (root)`.
    *   Click **Save**.

Your website will be live in a few minutes at the URL shown on that page (usually `https://YourUsername.github.io/repository-name`).
