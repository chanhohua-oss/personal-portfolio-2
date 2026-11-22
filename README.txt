# Christa Chan — Personal Website

## Files
- `index.html`: website structure and content
- `style.css`: visual design and responsive layout
- `assets/`: place your personal portrait here if you want to use a local image

## Add your portrait
The current hero area is a designed placeholder. To use your own photo:
1. Put your image in `assets/` and name it `profile.jpg`.
2. Open `index.html`.
3. Find `<div class="hero-image" ...> ... </div>` and replace the inner placeholder block with:
   `<img src="assets/profile.jpg" alt="Christa Chan portrait" class="profile-photo">`
4. Add this rule to `style.css`:
   `.profile-photo { width:100%; height:100%; object-fit:cover; display:block; }`

## Publish with GitHub Pages
1. Create a **Public** repository on GitHub, e.g. `personal-portfolio`.
2. Upload `index.html`, `style.css`, and the `assets` folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/(root)`, then Save.
6. Wait for deployment and open the URL shown in the Pages section.

## Before publishing
- Replace or keep the portrait placeholder.
- Check all text and personal details.
- Do not publish private contact details or sensitive information.
