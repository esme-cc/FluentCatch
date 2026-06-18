# FluentCatch

FluentCatch is an AI-powered spoken English learning app. It helps learners extract natural English expressions, phrases, collocations, and idiomatic patterns from any sentence or paragraph, then turns them into bilingual study cards and flashcards.

The original version uses Gemini for AI analysis and Google Sheets for cloud backup.

## Features

- Smart expression extraction from English sentences or paragraphs
- Chinese explanations for spoken English phrases and collocations
- Realistic bilingual dialogue examples
- Interactive word lookup inside generated examples
- Local flashcard review deck
- Daily curated expression practice
- Optional Google Sheets cloud backup and import
- Copy-ready Markdown output for notes or study materials

## How It Works

1. Paste an English sentence, dialogue, transcript, or paragraph.
2. FluentCatch sends the text to the backend AI endpoint.
3. Gemini analyzes the text and returns structured JSON.
4. The app displays expression cards with meanings, usage notes, and dialogue examples.
5. You can save expressions to a local flashcard deck.
6. If configured, selected cards can be backed up to Google Sheets.

## Tech Stack

- React
- TypeScript
- Vite
- Express
- Gemini API
- Google Apps Script + Google Sheets

## Requirements

Before running this project, make sure you have:

- Node.js installed
- A Gemini API key
- Optional: a Google account if you want to use Google Sheets sync

## Getting Started

### 1. Download Or Clone This Project

If you downloaded this project as a zip file, unzip it first.

If the app code is inside a subfolder named `fluentcatch`, enter that folder before running commands.

```bash
cd fluentcatch
```

### 2. Install Dependencies

```bash
npm install
```

This installs the packages required by the app. It will create a `node_modules` folder locally. Do not upload `node_modules` to GitHub.

### 3. Create Your Local Environment File

Copy the example environment file:

```bash
cp .env.example .env.local
```

Then open `.env.local` and fill in your own Gemini API key:

```env
GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
```

Do not share your real API key.

### 4. Run The App Locally

```bash
npm run dev
```

Then open:

```text
http://localhost:3000
```

## Google Sheets Cloud Sync

FluentCatch can optionally back up saved expression cards to Google Sheets.

The app uses Google Apps Script as a bridge between the web app and your Google Sheet.

### Setup Steps

1. Create a new Google Sheet.
2. Open the menu: Extensions -> Apps Script.
3. Copy the Apps Script code shown inside the FluentCatch cloud sync panel.
4. Paste it into Apps Script and save.
5. Deploy it as a Web App.
6. Set access to Anyone if you want the app to send data without Google login.
7. Copy the generated Web App URL.
8. Paste that URL into the cloud sync panel inside FluentCatch.

After this, selected expression cards can be saved to your Google Sheet.

## Environment Variables

The main environment variable is:

```env
GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
```

Optional:

```env
APP_URL="YOUR_APP_URL"
```

## Important Security Notes

Never upload or share files that contain real secrets.

Do not upload:

```text
.env
.env.local
.env.production
.env.development
```

Only upload:

```text
.env.example
```

Your `.env.example` file should contain placeholders only, for example:

```env
GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
```

If you accidentally publish a real API key, revoke or regenerate that key immediately.

## Recommended `.gitignore`

Make sure your `.gitignore` includes:

```gitignore
node_modules/
dist/
build/
coverage/
.DS_Store
*.log
.env*
!.env.example
```

This prevents local dependency folders and private key files from being uploaded.

## What To Upload To GitHub

Upload files like:

```text
src/
assets/
server.ts
package.json
package-lock.json
vite.config.ts
tsconfig.json
index.html
metadata.json
README.md
.gitignore
.env.example
```

Do not upload:

```text
node_modules/
.env
.env.local
dist/
build/
```

## Common Problems

### `GEMINI_API_KEY` is missing

Create `.env.local` and add:

```env
GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
```

Then restart the app.

### The app opens but AI analysis fails

Check:

- Your Gemini API key is correct.
- `.env.local` is in the same folder as `package.json`.
- You restarted the app after editing `.env.local`.

### Google Sheets sync does not work

Check:

- The Apps Script Web App URL is correct.
- The Apps Script deployment is set to Web App.
- Access permission is configured correctly.
- The Google Sheet still exists.
- You pasted the latest Apps Script code from the app.

### I cannot see `.env.local` on macOS

Files starting with a dot are hidden by default on macOS.

Press:

```text
Command + Shift + .
```

to show hidden files in Finder.

## For New Users

If you are new to coding, you can ask an AI assistant:

```text
Please help me configure and run this FluentCatch project step by step. I am a beginner. 
I need help installing dependencies, creating .env.local, adding my Gemini API key, and running npm run dev.
```

Do not send your real API key to anyone unless you fully trust the environment.

## License

Add your preferred license here, such as MIT, Apache-2.0, or a custom personal-use license.

