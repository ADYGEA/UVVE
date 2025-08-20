# UVVE V3 — Full App (Version 0.3) + Sign Up/Log In + Test Email

Fixes & additions:
- Buttons now type="button" to prevent accidental form submit page reloads.
- Robust storage with in-memory fallback (works even if localStorage is blocked).
- Visual toast shows "Signed up ✓" or "Logged in ✓".
- Optional debug panel: append ?debug=1 to URL to see JS errors quickly.
- **Send Test Email** button (visible after login) to trigger welcome email to current user.
- Adds body 'signed-in' class on entry.

EmailJS keys:
Open `index.html` and set:
window.UVVE_EMAILJS_SERVICE = 'service_xxx';
window.UVVE_EMAILJS_TEMPLATE = 'template_xxx';
window.UVVE_EMAILJS_PUBLIC  = 'public_xxx';

Deploy fast: https://app.netlify.com/drop
