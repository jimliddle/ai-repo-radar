# AI Repo Radar

AI Repo Radar is a single page web app for keeping up with AI projects on GitHub. It lists new and popular AI repositories, looks for the ones that are doing something genuinely different, and lets you ask Gemini questions about any of them (your key required). As with a lot of my projects, everything runs in your browser from one HTML file, with no server and no build step.

Try it at https://jimliddle.github.io/ai-repo-radar/

<img width="241" height="369" alt="image" src="https://github.com/user-attachments/assets/842cdcc1-ae15-4631-914b-09a7e1885017" />


## What it does

The app has five tabs:

- **New**: AI repositories created in the last 7, 30 or 90 days, ranked by stars.
- **Top**: the most-starred AI repositories of all time.
- **Gems**: recent projects ranked on how original they look rather than how popular they are. See [How Gems works](#how-gems-works).
- **Search**: search any public repository on GitHub. Plain words work, and so do GitHub's search filters such as `language:python`, `stars:>500`, `topic:llm` or `org:huggingface`. Your last eight searches are kept as shortcuts.
- **Saved**: projects you've saved to look at later, with a notes box for each one. "Refresh stats" updates their star counts.

On any project you can:

- **Save it for later.** Saved projects keep their notes and chats.
- **Ask Gemini about it.** Gemini is given the repository's details and its README, and the chat is kept for that project. There are ready-made questions for common things like "How do I get started with it?" and "What are good alternatives?".
- **Narrow the list** by text, language or star count, and sort by stars, forks, stars per day, recent activity or age.

A project counts as "AI" if its GitHub topics include one of: ai, llm, agents, machine-learning, deep-learning or generative-ai. You can change this list in Settings (up to six keywords).

## Getting started

1. Open the app. You can use the hosted copy above, or put `index.html` on any web host that serves over https.
2. Open **Settings** and add a Gemini API key. You can get one free from [Google AI Studio](https://aistudio.google.com/apikey). You only need it for asking questions and for the Gems tab; the lists work without it.
3. Optionally add a GitHub token. Without one, GitHub allows 10 searches a minute. A fine-grained token with no permissions at all raises that to 30.

You can also open `index.html` straight from your computer, but you won't be able to install it as an app that way (see below).

## Star ranges

The New, Top and Gems tabs each have a star range menu, so you can look at a particular band of projects, for example everything between 100 and 200 stars. There are presets (under 100, 100–500, 500–2k, 2k–10k, 10k+) and a custom option for any range. Each tab remembers its own range.

When the top of the range is 2,000 stars or fewer, the list asks GitHub for the most recently active projects first instead of the most starred. Otherwise a range like 100–200 would just show you the projects sitting at 199.

## How Gems works

Star counts mostly measure attention, so the Gems tab tries to find projects that are doing something new. A run works like this:

1. It fetches up to 100 AI repositories created in your chosen time window and star range (30 to 5,000 stars by default, which leaves out the projects everyone already knows about).
2. It drops awesome-lists, tutorials, courses, roadmaps and similar repositories.
3. It keeps the 20, 40 or 60 that are gaining stars fastest, measured in stars per day since they were created.
4. It reads each one's README and scores it three ways.

**Outlier score (0–100).** Each README is turned into an embedding with Gemini's embedding model (`gemini-embedding-001` by default). A project's score is based on how far it sits from its five closest neighbours in the batch. A score of 100 means it's the least like anything else in that run. The card also names the project closest to it.

**Gemini review (1–5).** All the candidates go to Gemini in one request. It rates how new each project's core idea is compared with well-known projects and techniques, and gives a one-line verdict and the project it most resembles. It is told to ignore popularity and marketing language.

**Hacker News.** The app looks for Hacker News stories that linked to the repository and shows the points and comment count, with a link to the discussion. Only links to that exact repository count.

The Gem score combines the three: 45% Gemini review, 35% outlier score and 20% Hacker News. If one of the checks fails, the score is worked out from the other two and the page says which one failed. A run costs two Gemini requests.

Some things to keep in mind:

- The outlier score is relative to the batch. A 90 means "unusual among these 40 projects", not "unusual among everything on GitHub".
- The Gemini review is the least reliable signal. It only knows what the model learned in training, and a well-written README can flatter it. It's most useful when it agrees with the outlier score.

## Installing it as an app

AI Repo Radar is a Progressive Web App (PWA), so you can install it and get its own window and icon. The page has to be opened from a web address (https) to do this; browsers won't install an app from a file on your computer.

- **Chrome or Edge (desktop or Android):** open the browser menu and choose "Install app" (on Android it may say "Add to Home screen"). If your browser offers it, an "Install app" button also appears at the top of the page.
- **iPhone or iPad:** open the page in Safari, tap the Share button, then "Add to Home Screen".
- **Safari on a Mac:** choose File, then Add to Dock.

Once installed, long-pressing the icon (Android) or right-clicking it (desktop) gives shortcuts straight to Gems, Search and Saved. Each tab also has its own link, such as `#gems`, if you want to bookmark one.

The app manifest and icons are built into the HTML file. Because the app is a single file, it has no service worker, which means it won't open without an internet connection. It needs GitHub and Gemini to do anything useful, so in practice this makes little difference, and your saved projects and notes are kept either way.

## Your data and keys

Everything the app stores stays in your browser on that device: saved projects, notes, chats, cached lists, settings and your keys. Nothing is sent to any server other than the services listed below. Settings has buttons to clear cached lists and search history, clear all chats, or clear everything.

Your Gemini key and GitHub token are never saved as plain text. They're encrypted with the browser's built-in cryptography (the Web Crypto API):

- **By default**, they're encrypted with AES-256-GCM using a random key that the browser keeps in IndexedDB. The browser lets the app use that key but won't let anything copy it out.
- **With a passphrase** (Settings, "Protect with a passphrase"), the encryption key is made from your passphrase using PBKDF2-SHA-256 with a random 16-byte salt and 600,000 rounds. The passphrase is never stored. You enter it once each time you open the app, and you can lock the keys again at any time. If you forget it, you can remove the saved keys and enter them again.

Each save uses a fresh random value as part of the encryption, so the stored text changes every time even if the keys don't. Your key is only ever sent to Google, over https, in a request header.

This protects your keys from being read straight out of browser storage. It has limits that are worth being clear about:

- Without a passphrase, anyone who can use your browser profile can open the app and use your keys, even though they can't read them from storage.
- While the keys are unlocked, any malicious code running inside the page could use them.
- Browser storage is shared by every page on the same web address. On GitHub Pages, that means every project under `yourname.github.io`. If you host other pages there, consider giving this app its own domain or host.

The most effective protection is on Google's side. In Google AI Studio or the Google Cloud console, restrict your key to the Gemini API only and to the web address you host the app on, and set a monthly spending cap. Then a leaked key is of little use to anyone else. For GitHub, use a fine-grained token with no permissions and an expiry date.

## Services it uses

| Service | Used for | Needs a key? |
| --- | --- | --- |
| GitHub API (`api.github.com`) | Search, repository details and READMEs | Optional token |
| GitHub raw files (`raw.githubusercontent.com`) | Reading READMEs for Gems | No |
| Gemini API (`generativelanguage.googleapis.com`) | Questions, embeddings and the Gems review | Yes |
| Hacker News search (`hn.algolia.com`) | Gems discussion check | No |
| jsDelivr (`cdn.jsdelivr.net`) | Two small libraries for formatting Gemini's answers | No |
| Google Fonts | The Figtree font | No |

The libraries are [marked](https://github.com/markedjs/marked) 18.1.3 and [DOMPurify](https://github.com/cure53/DOMPurify) 3.4.18. Both are pinned to exact versions and checked with Subresource Integrity, so a changed copy won't load. If they don't load, Gemini's answers are shown as plain text instead.

## Settings

| Setting | Default | Notes |
| --- | --- | --- |
| Gemini API key | none | Needed for questions and Gems |
| Gemini model | `gemini-flash-latest` | Always points to Google's newest Flash model. You can pin a specific version. |
| Gemini embedding model | `gemini-embedding-001` | Used by Gems |
| GitHub token | none | Raises the search limit from 10 to 30 a minute |
| AI topic keywords | ai, llm, agents, machine-learning, deep-learning, generative-ai | Up to six, matched against repository topics |

## Making changes

The whole app is `index.html`: markup, styles and script in one file, with no build step. Edit it and reload. The icons are stored inside the file as PNG images, and the app manifest is generated when the page loads, because a manifest built into the page needs the page's full address for its start URL.

## License

MIT. See [LICENSE](LICENSE).
