# Kimrose S. Achivar — E-Portfolio

Plain HTML + CSS (no frameworks, no build step). Works as-is on GitHub Pages.

## 1. Add your photos

Put your photos in the `images/` folder. The file names must match exactly, including capital letters,
because GitHub treats `Demo1.jpg` and `demo1.jpg` as different files. Keep the `.jpg` extension in lowercase.
A missing photo just shows a pink placeholder with its file name.

| Files | Section |
|---|---|
| `Demo1.jpg` to `Demo4.jpg` | CPE 104 demo teaching |
| `Graduation1.jpg` to `Graduation5.jpg` | Graduation |
| `Honor1.jpg` to `Honor3.jpg` | Honor student |
| `sslgdeco1.jpg` | Gymnasium decoration |
| `Varietyshow1.jpg`, `Oathtaking1.jpg` | Variety show, SSLG oath-taking |
| `Treeplanting1.jpg`, `Treeplanting2.jpg` | Tree-planting |
| `Ojt1.jpg`, `Ojt2.jpg` | OJT |
| `Frog1.jpg` to `Frog3.jpg` | Frog dissection |

Tip: phone photos are often 3 to 8 MB each. Resize them to about 1600 px wide first so the site loads quickly.

## 2. Videos

CPE 104, CPE 107 and HIS003 are embedded from Google Drive. Each Drive file must be shared as
**Anyone with the link: Viewer**, otherwise visitors will see "You need access".
Each video also has an "Open on Google Drive" link under it.
The introduction video at the top still points to `videos/intro.mp4`; replace it with a Drive embed
(`https://drive.google.com/file/d/FILE_ID/preview`) the same way.

## 3. Publish on GitHub Pages

1. Create a new repository on GitHub (for example `my-eportfolio`), set to Public.
2. Upload everything in this folder (`index.html`, `style.css`, `images/`, `videos/`).
   Keep `index.html` at the top level, not inside a subfolder.
3. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**,
   select branch `main` and folder `/ (root)`, then Save.
4. After a minute or two your site is live at `https://YOUR-USERNAME.github.io/my-eportfolio/`.

File names are case-sensitive on GitHub, so `Demo-1.jpg` and `demo-1.jpg` are different files.
