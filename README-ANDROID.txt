VEYROENT WEBSITE — ANDROID PUBLISHING GUIDE
=============================================

Your website is a responsive, static artist site. It can be hosted FREE with GitHub Pages.

WHAT'S INCLUDED
- index.html: website content
- style.css: black-and-white visual design
- script.js: mobile menu and platform links
- assets/: put your MP3 and images here

BEFORE YOU PUBLISH (OPTIONAL — YOU CAN DO THIS LATER)
1. Replace the demo music file reference with your MP3:
   Upload your song into assets/ and name it your-track.mp3.
   Or edit index.html to use your actual filename.
2. Add your real Spotify, SoundCloud and YouTube URLs in script.js:
   const links={spotify:'YOUR_SPOTIFY_URL',soundcloud:'YOUR_SOUNDCLOUD_URL',youtube:'YOUR_YOUTUBE_URL'};
3. Replace the photo/gallery placeholders with your own approved artist photos.
4. Replace the booking email placeholder in index.html with your booking email.
5. Add real merchandise store links when you have a store.

PUBLISH FREE FROM ANDROID
1. Download and extract this ZIP on your Android phone (Files app > Downloads > tap ZIP > Extract).
2. Open Chrome and go to https://github.com/ and create a free account or sign in.
3. On GitHub, tap +, then New repository.
4. Name it exactly: veyroent.github.io
   (If that exact name is unavailable, choose another repository name; your URL will then be username.github.io/repository-name.)
5. Set repository visibility to Public. Create the repository.
6. Open the new repository. Choose Add file > Upload files.
7. Upload index.html, style.css, script.js, and the assets folder with its contents.
   Important: index.html must be in the repository's top/root level, not inside another folder.
8. Commit the upload (tap Commit changes).
9. Open repository Settings > Pages.
10. Under Build and deployment, choose Deploy from a branch.
11. Select branch main and folder /(root), then Save.
12. Wait a few minutes and visit https://YOUR-GITHUB-USERNAME.github.io/
   If your GitHub username is exactly veyroent, the address is https://veyroent.github.io/

FREE ADDRESS VS CUSTOM DOMAIN
GitHub Pages hosting and the github.io address are free. A custom .com domain usually costs money and is not required.

ANDROID TIPS
- In Chrome, use the three-dot menu > Desktop site if GitHub's mobile layout hides upload or Pages settings.
- You can upload files one by one if selecting the whole folder is difficult.
- To update the site later, upload the changed files and commit the changes again.

NOTE
The site is a working starter design, but it does not yet contain your actual recordings, artist photos, platform URLs, booking email, or merch shop. Add those when ready. Do not publish private contact details unless you want them public.
