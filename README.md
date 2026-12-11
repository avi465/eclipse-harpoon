# Eclipse Harpoon

**Eclipse Harpoon** brings Neovim Harpoon-style, keyboard-first file pinning and instant slot navigation (Slots 1–5) to the Eclipse IDE. Pin your core working files once, jump across them with a single keystroke, restore exact cursor positions, and manage slots from a lightweight centered popup.

---

## Features

- **5 Quick-Access Slots (1–5):** Pin the active editor file to the next free slot or assign/overwrite a specific slot.
- **Duplicate Protection:** Prevents pinning the same workspace file twice; focuses and notifies you of its existing slot.
- **Instant Navigation + Cursor Restoration:** Jumping to a slot opens/focuses the file in the active `IWorkbenchPage` and restores the last known cursor line and character offset.
- **Keyboard-First Quick Menu (`Alt+E`):** Centered JFace `PopupDialog` displaying Slots 1–5, filename, workspace-relative path, and project name.
- **Status Bar Indicator:** Shows `[H:<slot>]` in the Eclipse status trim whenever you are viewing a pinned file (clickable to open the quick menu).
- **Per-Workspace Persistence:** Stores workspace-relative `IPath` strings and cursor positions in `InstanceScope` (`IEclipsePreferences`) so pins survive restarts and gracefully handle moved, deleted, or closed-project files.

---

## Default Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Alt+A` | Pin current editor file to the next available slot (1–5) |
| `Alt+1` – `Alt+5` | Jump directly to Slot 1–5 and restore cursor position |
| `Alt+E` | Toggle the Eclipse Harpoon Quick Menu popup |

### Quick Menu Shortcuts (`Alt+E`)

| Key | Action |
| :--- | :--- |
| `1` – `5` or `Enter` | Jump to the selected/numbered slot and close the popup |
| `Delete` / `Backspace` | Unpin the selected slot |
| `Up` / `Down` | Move selection |
| `Shift+Up` / `Shift+Down` | Reorder the selected slot up or down |
| `Alt+A` | Pin the currently active editor file |
| `Escape` / `Alt+E` | Close the popup |

All commands are also available under **Navigate → Harpoon** and via **Quick Access (`Ctrl+3`)**. Shortcuts can be customized in **Preferences → General → Keys**.

---

## Project Structure

```text
eclipse-harpoon/
├── .github/workflows/deploy-p2.yml
├── pom.xml
├── README.md
├── com.harpoon.eclipse.plugin/      # Core Eclipse plugin (eclipse-plugin)
├── com.harpoon.eclipse.feature/     # Feature packaging (eclipse-feature)
└── com.harpoon.eclipse.updatesite/  # P2 Update Site (eclipse-repository)
```

---

## Step 1: Push to GitHub and Enable GitHub Pages

1. Create a new GitHub repository (for example, `eclipse-harpoon`) and push this project to `main`:
   ```bash
   git init
   git add .
   git commit -m "Initial Eclipse Harpoon plugin and Tycho P2 build"
   git branch -M main
   git remote add origin https://github.com/<username>/<repo>.git
   git push -u origin main
   ```
2. In your GitHub repository, open **Settings → Pages**.
3. Under **Build and deployment → Source**, select **GitHub Actions**.
4. The `.github/workflows/deploy-p2.yml` workflow runs automatically on every push to `main`:
   - Executes `mvn -B clean verify` using JDK 17 and Maven Tycho.
   - Publishes `com.harpoon.eclipse.updatesite/target/repository/` (`content.jar`, `artifacts.jar`, `plugins/`, `features/`) directly to GitHub Pages.
5. Once the workflow finishes, your live Eclipse Update Site URL will be:
   ```text
   https://<username>.github.io/<repo>/
   ```

---

## Step 2: Install in Eclipse IDE (`Help → Install New Software...`)

1. Launch Eclipse IDE (2024-12 or compatible modern Eclipse on Java 17+).
2. Open **Help → Install New Software...**.
3. Click **Add...**:
   - **Name:** `Eclipse Harpoon`
   - **Location:** `https://<username>.github.io/<repo>/`
   - Click **Add**.
4. Expand **Productivity & Navigation** and check **Eclipse Harpoon**.
5. Click **Next >**, accept the EPL-2.0 license, and click **Finish**.
6. Restart Eclipse when prompted.

---

## Step 3 (Optional): Publish on Eclipse Marketplace for 1-Click Drag-and-Drop Installs

1. Sign in to [https://marketplace.eclipse.org](https://marketplace.eclipse.org) with your Eclipse Foundation account.
2. Click **Add Content → Listing**.
3. Fill in the plugin metadata (Title: `Eclipse Harpoon`, Category: `Editor` / `Tools`, License: `EPL 2.0`).
4. In the **Update Site URL** field, enter your GitHub Pages URL:
   ```text
   https://<username>.github.io/<repo>/
   ```
5. Enter the Feature ID `com.harpoon.eclipse.feature` and save the listing.
6. Users can now drag the **Install** button directly from the Eclipse Marketplace web page onto any running Eclipse workbench window.

---

## Building Locally

Requires **JDK 17+** and **Apache Maven 3.9+**:

```bash
mvn clean verify
```

The static P2 update site will be generated at:

```text
com.harpoon.eclipse.updatesite/target/repository/
```
