# MTSCC Pi App — Initial Public Portal

This is the first static, mobile-responsive public information portal for Mustapha Technical Skills and Creativity Center for Science and Islamic Study (MTSCC).

## Included
- Institutional overview, vision, mission and values
- Departments and centres
- Illustrative learning pathways
- Research and innovation overview
- English, Hausa and Arabic interface text (initial content)
- Mobile navigation and responsive layout

## Important scope notes
- This is a public information-site MVP, not yet a student information system or secure admin portal.
- No student records, passwords, payment processing or Pi authentication are implemented in this first version.
- Replace the placeholder contact email in `index.html` before launch.
- Do not claim accreditation, formal degree-awarding authority or certification until independently confirmed.

## Deploy with GitHub Pages
1. Create a public GitHub repository named `mtscc-main-app`.
2. Upload `index.html` and this `README.md` to the repository root.
3. In repository Settings → Pages, select Deploy from a branch, choose `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish. Open the HTTPS URL shown in Settings → Pages and verify it loads on mobile.
5. Only after the site works, return to Pi App Studio → Convert App and enter that exact URL.

## Next development stages
1. Confirm official contact details and institutional copy.
2. Add a real registration backend and privacy notice.
3. Add role-based student, instructor, researcher and founder portals.
4. Integrate Pi authentication and payments only after backend verification and testing against Pi's current developer documentation.
