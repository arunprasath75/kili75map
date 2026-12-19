# Money Tracker – setup (about 20 minutes, one time)

Do this on your **HP laptop**. You end up with:
- a website only you know about, which works offline on your iPhone and laptop
- a Google Sheet that keeps a synced copy and backups of your data

Your financial data is **never** put on the website. It's only in `my-finance-data.json`, on your devices and in your own Google Sheet.

---

## Part 1 – Put the app online (GitHub Pages, free)

1. Go to **github.com** and sign up or sign in.
2. Click **+** at the top right, then **New repository**.
   - Name: something hard to guess, for example `mt-a7k29`
   - Choose **Public**. Free GitHub Pages needs that, and the code holds no data.
   - Click **Create repository**.
3. On the new repository page, click **uploading an existing file**.
   Drag in these 6 files **and the `fonts` folder** from the zip:
   `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `fonts/`
   (Don't upload `Code.gs` or `my-finance-data.json`.) Then click **Commit changes**.
4. Go to **Settings**, then **Pages**. Under **Branch**, pick `main`, keep `/ (root)` and click **Save**.
5. Wait 1–2 minutes and refresh. GitHub shows your link:
   `https://<your-username>.github.io/mt-a7k29/`

## Part 2 – Create the sync Sheet (Google Apps Script)

1. Go to **sheets.new** to make a new blank Google Sheet. Name it **Money Tracker Data**.
2. Click **Extensions**, then **Apps Script**.
3. Delete what's in the editor. Open `Code.gs` from the zip and paste in all of it.
4. On the line `const SECRET = 'CHANGE-ME-to-a-long-random-phrase';`, replace the text inside the quotes with your own long phrase.
   Example: `const SECRET = 'nila-mango-7392-kaveri-thunder';`
   Write it down, because the app will ask for it.
5. Click **Save** (the disk icon).
6. Click **Deploy**, then **New deployment**. Click the gear icon and pick **Web app**, then set:
   - Execute as: **Me**
   - Who has access: **Anyone**
   - Click **Deploy**.
7. Google asks for permission. Click **Authorize access** and choose your account. If you see "Google hasn't verified this app", click **Advanced**, then **Go to … (unsafe)**. This is your own script, so it's safe. Then click **Allow**.
8. Copy the **Web app URL**. It looks like `https://script.google.com/macros/s/AKfy…/exec`.

> "Anyone" only means the link can be reached. Without your secret phrase, the script refuses every request. Keep the URL and the phrase private.

## Part 3 – First device (laptop or iPhone)

1. Open your GitHub Pages link.
2. Tap **Import data file** and choose `my-finance-data.json`.
3. Go to **More**, then **Google Sheet sync**. Paste the Web app URL and your secret phrase, then tap **Connect**.
   Your data uploads to the Sheet. Check the **Summary** and **History** tabs there.

## Part 4 – iPhone

1. Open the GitHub Pages link in **Safari** (it has to be Safari).
2. Tap **Share**, then **Add to Home Screen**, then **Add**.
3. Open it from the home-screen icon. Go to **More**, paste the same URL and secret phrase, and tap **Connect**. Your data downloads automatically.

You don't need to import the file again on the second device. Delete `my-finance-data.json` from Downloads once both devices show your data.

---

## Everyday use

- **Offline:** edit anything. Changes save on the phone and sync when you're back online. The pill at the top shows *Synced*, *Not synced* or *Offline*.
- **Monthly check-in (More tab):** update the gold rate, fund values, NAV, stock prices and card balances, add the EMI, then tap **Save snapshot**. This builds your net-worth chart.
- **After paying a card bill:** go to **Debts** and tap **Paid ✓**. The dates move forward and you type the new balance.
- **Backups:** the Sheet keeps the last 20 versions in its **Backups** tab. You can also tap **More → Download backup** now and then.
- **Hide amounts:** the eye button at the top blurs every number.

## If you edit on two devices at the same time

The app asks which version to keep: **OK** keeps this device's version, **Cancel** takes the Sheet's. To avoid this, let one device show *Synced* before you edit on the other.

## Updating the app later

Upload the new files to the same GitHub repository: **Add file**, then **Upload files**, drag them in and click **Commit changes**. Files with the same name are replaced. Each new version comes with a new `VERSION` in `sw.js`, and that's what tells your phone to update. The app then shows "A new version is ready → Reload".

If you change `Code.gs`, go to **Deploy**, then **Manage deployments**, then the **edit** icon. Set **Version: New version** and click **Deploy**. The URL stays the same.
