<p align="center">
  <img src=".github/readme/banner.svg" alt="Google Review Page" width="100%"/>
</p>

<h1 align="center">Google Review Page</h1>

<p align="center"><b>Simple landing page that sends customers straight to your Google review</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript"/>
</p>

<p align="center">
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-problem-statement">Problem</a> •
  <a href="#-solution">Solution</a> •
  <a href="#-workflow">Workflow</a> •
  <a href="#-code-snippet">Code</a> •
  <a href="#-getting-started">Getting Started</a>
</p>

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| **Core** | HTML5, CSS3, JavaScript |

## ❗ Problem Statement

> Happy customers rarely leave reviews because finding the review page takes too many steps.

## 💡 Solution

A single page (shareable as a QR code or link) that takes customers directly to the business review box.

## 🔄 Workflow

<p align="center">
  <img src=".github/readme/workflow.svg" alt="Workflow diagram" width="100%"/>
</p>

<details>
<summary><b>Step by step</b></summary>

1. Customer scans QR
2. Landing page opens
3. Tap review button
4. Google review opens

</details>

## 🧩 Code Snippet

From [`index.html`](index.html):

```html
  <script>
    // Create confetti
    function createConfetti() {
      const colors = ['#fbbf24', '#f59e0b', '#22c55e', '#3b82f6', '#ec4899', '#8b5cf6', '#ef4444'];
      const shapes = ['circle', 'square'];
      for (let i = 0; i < 50; i++) {
        const piece = document.createElement('div');
        piece.classList.add('confetti-piece');
        const color = colors[Math.floor(Math.random() * colors.length)];
        const shape = shapes[Math.floor(Math.random() * shapes.length)];
        piece.style.left = Math.random() * 100 + 'vw';
        piece.style.backgroundColor = color;
        piece.style.borderRadius = shape === 'circle' ? '50%' : '2px';
        piece.style.width = (Math.random() * 8 + 5) + 'px';
        piece.style.height = (Math.random() * 8 + 5) + 'px';
        piece.style.animationDuration = (Math.random() * 2 + 2) + 's';
        piece.style.animationDelay = (Math.random() * 1.5) + 's';
        document.body.appendChild(piece);
```

## 🚀 Getting Started

```bash
git clone https://github.com/chyk2468/googel-review-aph.git
cd googel-review-aph
start index.html
```

## 📁 Project Structure

```text
googel-review-aph/
├── assets/  (5 files)
├── docs/  (2 files)
├── architecture.html
├── index.html
└── README.md
```

---

<p align="center">Built by <a href="https://github.com/chyk2468"><b>@chyk2468</b></a> · ⭐ Star this repo if it helped you</p>
