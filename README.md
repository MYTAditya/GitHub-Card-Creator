<div align="center">
  <img src="./src/icon.svg" alt="Official Icon" width="100" />
  <h1 style="font-size: 28px; margin: 10px 0;">GitHub Card Creator</h1>
</div>

![](https://img.shields.io/github/created-at/MYTAditya/GitHub-Card-Creator?color=561BC5&style=for-the-badge&logo=GitHub)
![](https://img.shields.io/github/v/release/MYTAditya/GitHub-Card-Creator?color=a9e43a&style=for-the-badge&logo=GitHub)
![](https://img.shields.io/github/license/MYTAditya/GitHub-Card-Creator?style=for-the-badge&logo=BSD&color=AB2B28)
![](https://img.shields.io/github/languages/top/MYTAditya/GitHub-Card-Creator?style=for-the-badge&color=3178C6&logo=Typescript&logoColor=white)
![](https://img.shields.io/github/stars/MYTAditya/GitHub-Card-Creator?style=for-the-badge&logo=GitHub&color=01c45b)
![](https://visitor-badge.laobi.icu/badge?page_id=MYTAditya.GitHub-Card-Creator&left_text=VISITORS&logo=github&radius=0)

GitHub Card Creator is a free online tool for generating GitHub's official-style social preview cards — the same cards you see when a GitHub link (Repository, Issue, Pull Request, Discussion, Release etc.) is shared on social media. Use it to preview, embed, or download those cards for your own site or posts.

**🔗 Try it live:** [github-card-creator.vercel.app](https://github-card-creator.vercel.app)

> [!WARNING]
> This tool generates preview cards by linking to publicly available GitHub content and GitHub's own OpenGraph image service. It does not host, moderate, or control the content of the linked repositories, issues, commits, etc. The maintainer is not responsible for the content of any GitHub resource generated or linked to through this tool.

> [!NOTE]
> "GitHub" and the Octocat design are trademarks of GitHub, Inc. This project is an independent, unofficial tool made by Mastered YT Aditya and is not affiliated with, endorsed by, or sponsored by GitHub.

<details>
  <summary><b>Table of Contents</b></summary>

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)
- [Credits](#credits)

</details>

## Features

- 🗂️ Generate cards for **Repositories, Issues, Pull Requests, Discussions, Releases etc.**
- 🎨 Cards match GitHub's own social-preview card styling
- 🖼️ Download generated cards as images
- 🔗 Get embeddable card links/HTML for use on your own website or blog
- ⚡ Fast, client-side generation powered by Vite

## Tech Stack

- **[Vite](https://vitejs.dev)** — build tool and dev server
- **[TypeScript](https://www.typescriptlang.org)** — primary language
- **[Tailwind CSS](https://tailwindcss.com)** — styling
- **[Oxlint](https://oxc.rs)** — linting
- Deployed on **[Vercel](https://vercel.com)**

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org) (LTS recommended)
- npm

### Installation

```bash
# Clone the repository
git clone https://github.com/MYTAditya/GitHub-Card-Creator.git
cd GitHub-Card-Creator

# Install dependencies
npm install

# Start the dev server
npm run dev
```

Open the local URL Vite prints in your terminal (typically `http://localhost:5173`) to use the app.

### Build

```bash
npm run build
```

## Usage

1. Open the [live app](https://github-card-creator.vercel.app) (or your local dev server).
2. Paste a GitHub link — a repository, issue, pull request, discussion, or release.
3. Preview the generated card.
4. Download the card image or copy the embeddable link/HTML for use elsewhere.

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](./CONTRIBUTING.md) for setup instructions, coding guidelines, and the pull request process.

## Security

If you discover a security vulnerability, please **do not** open a public issue. See [SECURITY.md](./SECURITY.md) for how to report it responsibly.

## License

This project is licensed under the [BSD-2-Clause License](./LICENSE). Copyright ©️ 2025-Present, Mastered YT Aditya.

## Credits

Made with ❤️ by [Mastered YT Aditya](https://github.com/MYTAditya).

| Package Name                                                                                                                                      | Copyright                                           | License            |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- | ------------------ |
| [React](https://react.dev) & [React DOM](https://react.dev)                                                                                       | Meta Platforms, Inc. and affiliates                 | MIT License        |
| [lucide-react](https://lucide.dev)                                                                                                                | 2026 Lucide Icons and Contributors                  | ISC License        |
| [Feather](https://feathericons.com) (Included in Lucide)                                                                                          | 2013-2023 Cole Bemis                                | MIT License        |
| [react-icons](https://react-icons.github.io/react-icons)                                                                                          | 2018 kamijin_fanta &lt;kamijin@live.jp&gt;          | Custom License     |
| [Vite](https://vitejs.dev)                                                                                                                        | 2019-present, VoidZero Inc. and Vite contributors   | MIT License        |
| [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react)                                                                               | 2019-present, Yuxi (Evan) You and Vite contributors | MIT License        |
| [TypeScript](https://www.typescriptlang.org)                                                                                                      | Microsoft Corporation                               | Apache License 2.0 |
| [Oxlint](https://oxc.rs)                                                                                                                          | 2024-present VoidZero Inc. & Contributors           | MIT License        |
| [Tailwind CSS](https://tailwindcss.com) (via `@tailwindcss/postcss`)                                                                              | Tailwind Labs, Inc.                                 | MIT License        |
| [Autoprefixer](https://github.com/postcss/autoprefixer)                                                                                           | 2013 Andrey Sitnik &lt;andrey@sitnik.es&gt;         | MIT License        |
| [@types/react](https://www.npmjs.com/package/@types/react) & [@types/react-dom](https://www.npmjs.com/package/@types/react-dom) (DefinitelyTyped) | Microsoft Corporation                               | MIT License        |
