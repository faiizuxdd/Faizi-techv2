FAIIZU SERVER - PRIVATE USER ACCOUNTS + THREAD PANEL

Run locally:
  npm install
  npm start

Open the URL shown in the terminal. Use SIGN UP to create an account, then log in.
Each account sees only its own running tasks. A stop request is checked against the authenticated account on the server; changing a Task ID in the browser does not grant access to another user's task.

IMPORTANT DEPLOYMENT SETTINGS:
- Set SESSION_SECRET to a long, random secret value in your hosting environment.
- For Render, attach a persistent disk and set DATA_DIR to its mount path (for example /var/data). This keeps users.json across deploys/restarts.
- Do not commit users.json, cookies, or secrets to a public repository.
- HTTPS is recommended; the Secure session cookie flag is enabled when NODE_ENV=production.

The unused legacy index.js file is retained as supplied; package.json starts server.js.

ADMIN PANEL:
  Open /pooradmin on your website.
  Set ADMIN_USERNAME and ADMIN_PASSWORD in Render Environment Variables.
  Also set SESSION_SECRET to a long random value. Do not use the normal user signup as an admin account.

Admin features: overview, all running threads, stop any thread, view running-thread logs, block/unblock/delete users, announcements, maintenance mode, and activity log. User thread ownership remains enforced on the server.
Persistent Render disk: set DATA_DIR to the mounted disk path so users.json, audit.json, and settings.json survive restarts.
