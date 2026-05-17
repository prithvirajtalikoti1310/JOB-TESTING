# 🚀 Deploying CareerCraft to GitHub Pages

Congratulations! Your **CareerCraft Portal & Prep Hub** is ready to be shared with the world. Follow this simple guide to deploy your single-page app live online for free using **GitHub Pages**.

We have created a packaged archive of your project on your Desktop: `careercraft.zip`.

---

## 🛠️ Method 1: Web Browser Upload (Easiest & Fastest)

If you don't want to use the command line, you can deploy in 2 minutes directly from your web browser:

1. **Unzip the Files**:
   * Double-click `careercraft.zip` on your Desktop to extract the folder.

2. **Create a GitHub Repository**:
   * Go to [github.com](https://github.com) and log in.
   * Click **New** (or the **+** icon in the top right -> **New repository**).
   * Name your repository (e.g., `careercraft` or `job-portal`).
   * Set the visibility to **Public** (required for free GitHub Pages).
   * Do **NOT** initialize with a README, `.gitignore`, or license.
   * Click **Create repository**.

3. **Upload the Files**:
   * On the quick-start page, click the **"uploading an existing file"** link under the *"...or create a new repository on the command line"* section.
   * Drag all files and folders from the extracted `careercraft` folder (including `index.html`, `styles.css`, `script.js`, and the `assets` folder) and drop them into the web page.
   * *Note: Drag the contents of the folder directly, so `index.html` is at the root of the repository.*
   * Wait for the files to upload, write a commit message (e.g., "Initial deploy"), and click **Commit changes**.

4. **Enable GitHub Pages**:
   * Go to the **Settings** tab in your repository.
   * In the left sidebar, under the *Code and automation* section, click on **Pages**.
   * Under **Build and deployment** -> **Source**, select **Deploy from a branch**.
   * Under **Branch**, change **None** to **main** (or `master`), keep the folder as `/ (root)`, and click **Save**.
   * Wait 1–2 minutes, then refresh the page. You will see a banner at the top of the Pages section: *"Your site is live at..."* with your URL!

---

## 💻 Method 2: Git Command Line (For Developers)

If you prefer using the terminal:

1. Open your Terminal application.
2. Run these commands to initialize Git, commit the workspace, and push to a new GitHub repository:

```bash
# 1. Navigate to your project directory
cd /Users/prithviraj/WATCH

# 2. Initialize a local git repository
git init

# 3. Add all project files
git add index.html styles.css script.js assets/

# 4. Commit the changes
git commit -m "feat: initial release of CareerCraft"

# 5. Rename primary branch to main
git branch -M main

# 6. Link to your new GitHub repository (replace with your username and repo name)
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME.git

# 7. Push the files to GitHub
git push -u origin main
```

8. Go to your repository settings on GitHub, navigate to **Pages** in the left sidebar, select the **main** branch, and click **Save**.

---

### 🌐 Your Live Site Address
Once deployed, your application will be available at:
`https://<YOUR_GITHUB_USERNAME>.github.io/<YOUR_REPO_NAME>/`

Enjoy sharing your high-end CareerCraft application! 🚀
