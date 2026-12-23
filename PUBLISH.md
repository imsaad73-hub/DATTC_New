# Publishing this repository (about 5 minutes)

These steps use your own GitHub sign-in in your browser; no password is shared with anyone.

1. Sign in at https://github.com as imsaad73-hub (change your password first if it was ever shared).
2. Click **New repository**. Name: `DATTC`. Visibility: **Public**. Do not add a README, .gitignore or licence (this folder already has them). Click **Create repository**.
3. On the new empty repository page, click **uploading an existing file**, drag in the *contents* of this folder (not the folder itself), and click **Commit changes**.
   - Alternatively, from a terminal in this folder:
     ```
     git init && git add . && git commit -m "DATTC-H code and data for the manuscript"
     git branch -M main
     git remote add origin https://github.com/imsaad73-hub/DATTC.git
     git push -u origin main
     ```
     (Git will open a browser sign-in or ask for a personal access token; never type your account password into scripts.)
4. Archive a citable copy: sign in at https://zenodo.org with GitHub, open **GitHub** in your Zenodo account settings, switch the `imsaad73-hub/DATTC` repository **On**, then on GitHub create a release (tag `v1.0`). Zenodo mints a DOI within minutes.
5. Put the URL and the Zenodo DOI into the Data Availability Statement of the manuscript (the yellow-highlighted text).
