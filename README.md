# ClipFlow PWA

A free, local-first ADHD-friendly productivity app for clipping work.

## Features
- One-tap clock in/out and break tracking
- Daily time-block schedule; add, edit, complete and reset tasks
- Sample clipping-day template
- Focus timer with 15, 25, 45 and 60 minute presets
- Daily progress and recent work-session history
- End-of-day review notes
- JSON backup export/import
- Installable PWA with basic offline cache

## Important limitations
- Data is saved in this browser on this device. Export backups regularly; clearing browser/site data can erase it.
- iOS may suspend the app in the background. The timer recalculates elapsed time from timestamps when reopened, but it cannot guarantee a continuously visible background timer.
- Push notifications are not configured. Focus completion notification is only attempted while the app is open and permission is granted.
- This is a personal productivity tracker, not payroll-certified timekeeping.

## Free iPhone setup
1. Create a free GitHub account and a new public repository named `clipflow`.
2. Upload all files in this folder to the repository root.
3. Open repository Settings → Pages.
4. Under Build and deployment, select Deploy from a branch, `main`, and `/ (root)`, then Save.
5. When GitHub gives you the HTTPS site URL, open it in Safari on your iPhone.
6. Tap Share → Add to Home Screen.

You can also use Netlify Drop at https://app.netlify.com/drop for free static hosting (account may be needed to manage the site).
