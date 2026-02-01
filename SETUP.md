# Morning Gratitude — Setup Guide

## What you have
- `index.html` — the main page (do not edit)
- `messages.json` — your messages (THIS is the only file you ever edit)

---

## Step 1: Create a GitHub account
- Open Safari on your iPhone
- Go to https://github.com
- Tap "Sign up" and create a free account

## Step 2: Create a new repository
- Tap the "+" icon → "New repository"
- Name it: `gratitude`
- Scroll down and check "Add a README file"
- Tap "Create repository"

## Step 3: Upload your files
- Inside your new repository, tap "Add file" → "Upload file"
- Upload `index.html`
- Tap "Commit changes"
- Repeat for `messages.json`

## Step 4: Enable GitHub Pages (free hosting)
- Tap "Settings" (top right of your repository)
- Scroll down to "Pages"
- Under "Branch", select `main`
- Tap "Save"
- Wait 30 seconds — GitHub will give you a live URL like:
  `https://YOUR-USERNAME.github.io/gratitude/`

## Step 5: Test it
- Open that URL in Safari
- A random message should appear with a play button
- Tap the play button to hear it spoken aloud
- Tap "another message" to get a new random one

## Step 6: Program your NFC tag
- Download "NFC Tools" from the App Store (free)
- Open the app → tap "Write"
- Select "URL"
- Paste your GitHub Pages URL
- Tap your NFC tag with your iPhone
- Done! Anyone who scans it will get a random gratitude message

---

## How to add new messages in the future
Just edit `messages.json` on GitHub. Each message looks like this:

```
{
  "id": 11,
  "category": "motivation",
  "message": "Your message text goes here.",
  "background": "#a8d5ba",
  "accent": "#3a8a5c"
}
```

- `id` — just the next number in line
- `category` — gratitude, motivation, mindfulness, self-love (or invent new ones)
- `message` — your text
- `background` — a soft color for the page glow (use any hex color)
- `accent` — a darker shade for the text and details

That's it. No code changes needed, ever.
