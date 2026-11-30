# Bookstery

**Turn any book into a messenger chat.** → [bookstery.com](https://bookstery.com)

![Bookstery: a book turned into a messenger chat](og-image.png)

Bookstery takes a book, finds the characters and their lines, and lays the dialogue out as a messenger-style conversation with names, avatars and speech bubbles. Long stretches of dialogue become as easy to follow as a group chat.

This repository holds the static marketing site for [bookstery.com](https://bookstery.com): the landing page in English and Ukrainian, plus the legal pages.

## What Bookstery does

1. **Sign in with Google.** You don't need to create a new account or password.
2. **Upload a book** as `.epub`, `.fb2` or `.txt`.
3. **Pick a mode.** **Lite** is free. **Medium** and **Pro** are paid and are more accurate at working out who said what.
4. **Set up the cast.** Review the characters Bookstery found and give each one an avatar, either from the gallery or your own image.
5. **Choose a style** from the ready-made templates, including notebook, chalkboard, coffee, space, noir and typewriter. Or build your own in the template constructor, by hand or by describing it in words and letting AI set it up. You can save up to 5 of your own templates.
6. **Download and share** the result as HTML, PDF or EPUB.

### Highlights

- 💬 **Every character is easy to tell apart,** with their own name, colour and avatar.
- 📱 **Mobile-first:** pages adapt to any screen size.
- 🎨 **Ready-made templates,** from playful styles for kids to late-night noir.
- ✨ **Design your own style with AI:** describe it in words and fine-tune it in the constructor.
- 🆓 **Free to start:** Lite mode costs nothing.
- 🔁 **Results can be improved:** re-parse a book with a more accurate mode if the speakers come out mixed up.

## Site structure

```
.
├── index.html            # Landing page (English, default)
├── uk/
│   ├── index.html        # Landing page (Ukrainian)
│   ├── privacy/index.html
│   └── terms/index.html
├── privacy/index.html    # Privacy Policy
├── terms/index.html      # Terms of Service
├── fonts/                # Self-hosted Caveat and Neucha (woff2) with their OFL licences
├── favicon.ico           # Site icon (same file as the Nuxt app's)
├── og-image.png          # 1200×630 link preview for Discord, Telegram, X, etc.
├── robots.txt
└── sitemap.xml           # Includes hreflang alternates for en / uk
```

Each page is plain HTML with inline CSS and JavaScript. There is no build step and no external dependencies; fonts are served from `/fonts/`.

## Run locally

Serve the folder from its root so that absolute paths such as `/favicon.ico` and `/uk/` resolve:

```bash
python3 -m http.server 8080
```

Then open <http://localhost:8080>.

## Deployment notes

- **Upload the folder to the root of `https://bookstery.com/`.** The canonical URLs, `og:image` and the sitemap all use absolute `https://bookstery.com/...` addresses.
- **"Try it for free" starts Google sign-in** on the API at `https://api.bookstery.com/api/v1/auth/login-via-google`. After sign-in it sends the user to `https://bookstery.com/dashboard`. Both URLs are set in the `BOOKSTERY` config object near the end of `index.html` and `uk/index.html`.
- **Refresh cached link previews after changing `og-image.png`.** Use `@WebpageBot` for Telegram, or add a query string such as `?v=2` to the link.

## Links

- 🌐 Website: [bookstery.com](https://bookstery.com)
- 🇺🇦 Ukrainian version: [bookstery.com/uk](https://bookstery.com/uk/)
- 📄 [Privacy Policy](https://bookstery.com/privacy/) · [Terms of Service](https://bookstery.com/terms/)
