# Southern Paradise Landscapes Manager — v1.0

## Included
- Mobile-first dashboard
- Customer records
- Job scheduling and completion
- Invoices and payment status
- Expense tracking
- Monthly cash-flow snapshot
- JSON backup and restore
- PWA manifest and offline service worker

## Important storage and team note
This version stores records in browser localStorage on the device. It does not sync between devices or provide employee accounts. For multi-person team access, a secure hosted database, authentication, permissions, and synchronization are required. Export backups regularly.

## Install as an Android home-screen app
A PWA must be served from a secure HTTPS website to enable service-worker offline support and normal installation. Upload the contents of this folder to an HTTPS static host. Open the hosted URL in Chrome on Android, then use the browser menu and choose **Install app** or **Add to Home screen**.

Opening index.html directly from a file manager works for a basic local preview, but PWA installation/offline caching will not work from a file:// URL.

## Data safety
Do not clear Chrome site data unless you have exported a backup. Backups are JSON files and can be restored from Settings.
