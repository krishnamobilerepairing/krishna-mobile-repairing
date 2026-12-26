KRISHNA MOBILE REPAIRING - FIXED REGISTRATION FIRST WEBSITE

WHAT THIS BUILD DOES
- Opening the main website URL (/) shows the customer registration form first.
- QR visitors can use /?source=qr; the QR-source marker is recorded.
- The form asks only for Name and 10-digit mobile number.
- After successful Netlify Forms submission, the customer is sent to /home.html.
- Customer submissions are visible in Netlify Dashboard > Forms > customer-registration.

IMPORTANT DEPLOY STEPS
1. Deploy the CONTENTS of this ZIP to the SAME existing Netlify site (not a new site).
2. In Netlify, open Forms and ensure form detection is enabled. If Netlify asks to enable form detection, enable it and redeploy.
3. Submit a test registration on the published site. Check Netlify Dashboard > Forms > customer-registration.
4. Use the main production site URL for customers and QR. Do not use a deploy-preview URL containing a long deployment ID.

QR TARGET IN THIS PACKAGE
https://radiant-starlight-ba99d8.netlify.app/?source=qr

NOTE
This ZIP cannot publish itself to your Netlify account. The new files must be deployed to the existing site before the live link and QR form will work.
