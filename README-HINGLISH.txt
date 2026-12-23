ANIMEVERSE – Setup Guide (Hinglish)

FILES
- index.html: main app
- manifest.webmanifest: installable app details
- sw.js: offline cache
- icons/: app icons

IMPORTANT
- Tumhari anime status isi browser/device ke local storage mein save hoti hai.
- Backup button se JSON file download karo; Restore se import karo.
- Release updates ke liye app external search links open karta hai. App khud live dates verify/store nahi karta.
- Progress preference 'Status only' rakhi gayi hai; episode counters include nahi kiye gaye.
- Free hosting ke liye GitHub Pages use kar sakte ho. Free GitHub account par repository public rakhni hoti hai; hosted website public URL par accessible hogi.

GITHUB PAGES DEPLOY (PHONE SE BHI)
1. github.com par account banao/sign in karo.
2. New repository banao: animeverse (Public).
3. Add file > Upload files select karo.
4. Is ZIP ke andar ki saari files/folders upload karo (ZIP file khud nahi).
5. Commit changes.
6. Repository Settings > Pages.
7. Build and deployment mein Deploy from a branch select karo.
8. Branch: main; folder: /(root); Save.
9. Kuch minutes baad Settings > Pages par published URL milega.
10. Android Chrome mein URL kholo > ⋮ > Install app (ya Add to Home screen).

NOTE
GitHub Pages static hosting HTTPS provide karta hai, jo PWA install ke liye required hai.
App ko kisi bhi time manually install/host karna hoga; is ZIP se phone par automatic installation nahi hoti.
