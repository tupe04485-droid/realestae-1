# Property Deal Passport — Starter Website

This is a beginner-friendly static website for GitHub Pages.

## Features
- Marathi, Hindi and English language selector
- Property categories: residential, commercial, agricultural, plot and other
- Search and filters for Shirdi, Rahata and Shrirampur
- Add property listing and enquiry demo
- Responsive mobile and laptop layout
- GitHub Pages deployment workflow included

## Publish on GitHub Pages
1. Extract this ZIP file.
2. Upload **all files inside the extracted folder** to the root of your GitHub repository (not the containing folder).
3. Make sure `index.html`, `style.css`, `script.js` are visible at the repository root.
4. Open Settings → Pages. Under Build and deployment, choose **GitHub Actions**.
5. Commit/push the files. Open Actions and wait for the workflow to finish with a green check.
6. Your site URL will be `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.

## Important limitations
This is a front-end demo, not a production real-estate platform.
- Listings are saved only in the current browser using localStorage.
- Other visitors cannot see listings added by you.
- Enquiries are not sent to property owners.
- No login, admin verification, broker authorisation, document verification, cloud database or payment feature is included.
- Demo listings and Passport IDs are illustrative only and do not verify ownership or legal title.

For a real launch, connect a secure backend/database (for example Supabase), implement server-side access controls and admin verification, and obtain legal/privacy review. Never upload Aadhaar, PAN, sale deeds or other sensitive documents to this demo.
