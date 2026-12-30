# My Quarter

A private day planner and journal that runs in the browser on a phone or computer. The app files are static. Sign-in and saved data live in your own Firebase project.

**What is private:** your entries and your plan are stored in Firebase, and only your account can read them. Anyone who finds the web address sees a sign-in page. The app code contains no personal details. As the owner of the Firebase project, you can also see your entries in the Firebase console, so protect that Google account with two-step verification.

Menu names in these consoles move around now and then. If one doesn't match, look for the nearest equivalent.

## 1. Create the database and your login

1. Go to https://console.firebase.google.com and create a project. You can turn Analytics off. Stay on the free Spark plan.
2. Open **Security > Authentication**, choose **Get started**, and turn on **Email/Password**.
3. On the **Users** tab, choose **Add user**. Enter your email and a long, unique password.
4. On the **Settings** tab, look under **User actions** and switch off account creation (sign-up), so nobody else can make an account.
5. Open **Firestore Database** and choose **Create database**. Pick **production mode** and a location near you, such as Toronto (`northamerica-northeast2`). The location can't be changed later.
6. On the Firestore **Rules** tab, replace everything with the contents of `firestore.rules`, then **Publish**. Don't skip this one: it is what keeps your journal private.

## 2. Connect the app

1. In Firebase, open **Project settings > General > Your apps** and add a **Web** app. Leave Firebase Hosting unticked.
2. Copy `apiKey`, `authDomain`, `projectId` and `appId` from the config it shows.
3. Open `docs/config.js` in any text editor, paste each value between its quotes, and save.

These four values are meant to be visible in web apps. Never add a service account key or your password to these files.

## 3. Put it on GitHub

1. On https://github.com/new create a repository, for example `my-quarter`, and set it to **Private**.
2. Choose **uploading an existing file** and drag in everything from this folder: `docs`, `README.md` and `firestore.rules`.
3. Commit. Don't upload `my-plan.json` or any backup file.

## 4. Make it live

**With a private repository (free):** use Cloudflare Pages.

1. Sign in at https://dash.cloudflare.com and create a **Pages** project connected to GitHub.
2. Give it access to this one repository only.
3. Production branch `main`, framework preset none, build command blank, output directory `docs`.
4. Deploy. You get an address ending in `.pages.dev`.

**With GitHub Pages instead:** open **Settings > Pages** in the repository, choose **Deploy from a branch**, then `main` and `/docs`. This needs a public repository on GitHub's free plan, or a private one on GitHub Pro. The site address is public either way, and the sign-in still protects your data.

Every change you commit goes live by itself.

## 5. First sign-in

1. Open the address and sign in with the user from step 1.
2. Choose `my-plan.json` when it asks.
3. On an iPhone, open it in Safari and use **Share > Add to Home Screen**. On Android, use Chrome's menu and **Add to Home screen** or **Install app**.
4. Tick something on your phone and check that it appears on your computer.

## Looking after it

- **Backups:** Settings > Download backup, about once a month. The file holds your journal in plain text, so keep it somewhere safe.
- **Offline:** once opened, the app works without a connection and syncs later.
- **Shared computers:** untick **Keep me signed in**, and sign out when you finish.
- **Next quarter:** load a new plan file from Settings. Your journal stays.
- **Journal prompts:** edit `docs/prompts.js`.

## If something goes wrong

| What you see | What to check |
|---|---|
| "Paste your Firebase config" | `docs/config.js` is still empty, or the change hasn't been committed |
| "The database refused" | The rules from step 1.6 aren't published |
| "Email sign-in isn't turned on yet" | Step 1.2 |
| "That email and password don't match" | Add the user in step 1.3, or use the reset link |
| Blank page after deploying | The output directory must be `docs` |

Built with the Firebase JavaScript SDK 12.19.0 (Apache 2.0) and the Figtree and Gabarito fonts (SIL Open Font License).
