# 🔐 Random-Password-Generator

A minimal, modern random password generator with a soft glassmorphism UI and one-click copy. Built with vanilla HTML, CSS, and JavaScript - no frameworks, no dependencies, no AI-slop design.

![Status](https://img.shields.io/badge/status-active-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
![Made with](https://img.shields.io/badge/made%20with-HTML%20%7C%20CSS%20%7C%20JS-orange)

---

## ✨ Features

- **Instant generation** - passwords regenerate live as you tweak settings
- **Adjustable length** - from 6 to 32 characters via a smooth slider
- **Custom character sets** - toggle uppercase, lowercase, numbers, and symbols independently
- **One-click copy** - copies to clipboard with a subtle toast confirmation
- **Cryptographically secure** - uses `window.crypto.getRandomValues()` for true randomness
- **Modern UI** - soft glassmorphism cards, minimal gradients, no overkill
- **Fully responsive** - works beautifully on mobile and desktop
- **Zero dependencies** - pure HTML, CSS, and JavaScript

---

## 🚀 Live Demo

👉 **[Try it here](https://khdxsohee.web.app/projects/ran-pass.html)**

---

## 📸 Preview

> A calm, gradient-backed card with a monospace password field, a copy button, a length slider, and four toggle pills - nothing more, nothing less.
<img width="1366" height="642" alt="image" src="https://github.com/user-attachments/assets/24a5ab99-2e41-4d2b-aa37-4425bd5abedc" />

---

## 🛠️ Usage

1. Open `index.html` in any modern browser - that's it.
2. Adjust the **length slider** to your preferred password length.
3. Toggle the **character options** (A-Z, a-z, 0-9, !@#) as needed.
4. Click the **copy icon** to copy the generated password.
5. Hit **generate password** to force a new one.

No build step. No install. No config.

---

## 📁 Project Structure

```
random-password-generator/
├── index.html      # Full app (HTML + CSS + JS in one file)
└── README.md       # You are here
```

The entire app lives in a single `index.html` file for simplicity and portability.

---

## ⚙️ How It Works

- **Character pool building** - The selected checkboxes determine which character sets are merged into a single `allowedChars` string.
- **Secure randomness** - A `Uint32Array` is filled with `crypto.getRandomValues()`, then each value is used to pick a character via modulo.
- **Fallback safety** - If the browser doesn't support `crypto`, it falls back to `Math.random()` (rare, but handled).
- **At-least-one rule** - If you uncheck every option, the generator auto-enables lowercase so you never get an empty password.
- **Clipboard** - Uses the modern `navigator.clipboard.writeText()` API with a `document.execCommand` fallback for older browsers.

---

## 🧩 Browser Support

| Browser | Support |
|---------|---------|
| Chrome / Edge | ✅ Latest |
| Firefox | ✅ Latest |
| Safari | ✅ Latest |
| Mobile browsers | ✅ Responsive |

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome.

1. Fork the repo
2. Create a branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** - free to use, modify, and distribute.

---

## 👤 Author

**khdxsohee**
- GitHub: [@khdxsohee](https://github.com/khdxsohee)

---

<p align="center">
  <sub>Built with a bit of care - no frameworks, no bloat, just clean code.</sub>
</p>
