# Abhishek & Mahima — Wedding Invitation Website

A static, mobile-friendly trilingual wedding invitation for GitHub Pages.

## Included
- English / नेपाली / हिन्दी language switcher
- Countdown to 18 January 2027
- Wedding: Chandragiri Hills Resort, 18 January 2027
- Reception: Taaj Reception Banquet and Event Venue, Baluwatar, 20 January 2027
- Google Maps search links for both venues
- Guest greeting via `?name=Guest%20Name`
- Gallery preview inputs
- RSVP message sharing (uses the device share sheet where available)

## Before publishing
1. Confirm the ceremony and reception start times.
2. Add the Mehendi event once date, time and venue are confirmed.
3. Add real couple photos to the gallery. The current gallery controls preview selected images locally; they do not upload photos to the live site.
4. For a true stored RSVP list, create a Google Form and replace the current RSVP message-sharing behavior with its URL.
5. Check the exact Nepali/Hindi invitation wording and venue map pins before distributing.

## Publish with GitHub Pages (free)
1. Create/sign in to a GitHub account at https://github.com/.
2. Create a **public** repository named `abhishek-mahima-wedding`.
3. Choose **Add file → Upload files**.
4. Upload `index.html` to the repository root. You can also upload this README.
5. Commit the upload.
6. Open **Settings → Pages**.
7. Under **Build and deployment**, choose **Deploy from a branch**.
8. Choose branch `main` and folder `/(root)`, then Save.
9. Wait for GitHub Pages to publish. The URL will look like:
   `https://YOUR-USERNAME.github.io/abhishek-mahima-wedding/`

GitHub Pages sites on GitHub Free require a public repository. The site itself is public, so do not put private phone numbers or sensitive information in the code.

## Personalised link examples
- `https://YOUR-USERNAME.github.io/abhishek-mahima-wedding/?name=Department%20of%20CCM`
- `https://YOUR-USERNAME.github.io/abhishek-mahima-wedding/?name=The%20Shah%20Family`

## Notes
- The wedding countdown currently targets 18 January 2027 at 10:00 AM Nepal time as a temporary placeholder. Update the time in `index.html` once confirmed.
- Map buttons use Google Maps search URLs, not verified venue pins. Check the exact pin before sending invitations.
