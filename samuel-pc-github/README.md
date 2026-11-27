# Pixel Drift Desktop

A browser desktop with games, named documents, Python, a code editor, Spotify embeds, movies, live wallpapers, and Drift AI.

## Publish on GitHub

1. Extract the ZIP on your computer.
2. Open your GitHub repository, such as `samuel-pc`.
3. Choose **Add file → Upload files**. Upload the extracted contents, including the `.github` folder, into the repository's top level. The `index.html` file should appear directly in the main file list. Commit the upload to `main`.
4. Open **Settings → Pages**. Set **Source** to **GitHub Actions**.
5. Open **Actions → Publish desktop website → Run workflow**. Choose `main` and click **Run workflow**. Wait for a green check.
6. Return to **Settings → Pages** for the website address. Add `index.html` after its final slash when sharing it.

For the repository `sjhancock102413-cmd/samuel-pc`, the expected address is:

`https://sjhancock102413-cmd.github.io/samuel-pc/index.html`

The address becomes available after a successful deployment. Future uploads to `main` publish automatically.

If you upload only `index.html`, you can instead select **Deploy from a branch → main → /(root) → Save** in Pages settings.

## Open on your PC

Double-click `index.html`. Online games, Spotify, movies, the Python runtime, and the first AI download need internet access. There are no packages to install or build commands to run.

## Saved files and the owner panel

Notes, files, and preferences are stored in each visitor's browser. Files saved in the local HTML page do not automatically transfer to the hosted address. Use **Files → Back up files**, then **Restore backup** on the hosted website.

Open **Start → Admin** and enter your existing four-digit code. The panel changes the desktop name and note in that browser. This HTML-based lock can be inspected or bypassed by a visitor. It does not provide secure account authentication or shared administration of the public website.

Spotify controls playback availability. Movie search opens streaming options. Windows batch files can be edited, saved, and downloaded. Python scripts run in the website's Python app. Drift AI downloads its model on first start.

Publishing uses the [official GitHub Pages static-site workflow](https://github.com/actions/starter-workflows/blob/main/pages/static.yml).
