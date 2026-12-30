# 🎮 JavaScript XO Game

A clean **Tic-Tac-Toe (X / O)** game built with plain **HTML, CSS and JavaScript** — no frameworks, no build step, no dependencies. You play **X** against a computer opponent (**O**) that never misses a win and always blocks yours.

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Dependencies-0-brightgreen.svg?style=for-the-badge" alt="Zero dependencies">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [Features](#-features)
- [Screenshots](#-screenshots)
- [How to Play](#-how-to-play)
- [How the Computer Thinks](#-how-the-computer-thinks)
- [Getting Started](#️-getting-started)
- [Project Structure](#-project-structure)
- [Technologies Used](#-technologies-used)
- [Contributing](#-contributing)
- [License](#-license)
- [Connect with Me](#-connect-with-me)

## 🚀 Features

- 🎮 **Player vs Computer** — you are **X**, the computer answers as **O** half a second later.
- 🧠 **Sensible opponent** — it takes a winning move, blocks yours, prefers the centre, otherwise picks a free cell.
- 🏆 **Winner highlight** — the winning line turns green and grows with a short animation.
- 🤝 **Draw detection** — a full board with no line is announced as a draw.
- 🔄 **Play Again** — one click clears the board for the next round.
- 📱 **Responsive** — the board scales to phones, tablets and desktops.
- ⚡ **Zero dependencies** — one HTML page, one stylesheet and one script.

## 👀 Screenshots

| Desktop | Mobile |
| :---: | :---: |
| ![Desktop preview](./src/images/desktop.png) | ![Mobile preview](./src/images/mobile.png) |

## 🕹 How to Play

1. Open the game — an empty 3 × 3 board appears.
2. Click any free cell to place your **X**.
3. The computer places its **O**.
4. The first to line up three marks in a row, column or diagonal wins.
5. Press **Play Again** to start a new round.

## 🧠 How the Computer Thinks

On every turn the computer checks, in this order:

| Priority | Move |
| :---: | --- |
| 1 | **Win** — complete its own line of three if it can. |
| 2 | **Block** — stop the line you are about to complete. |
| 3 | **Centre** — take the middle cell if it is still free. |
| 4 | **Any cell** — otherwise choose a random free cell. |

It can be beaten with a good opening (try a corner) — which is exactly what makes it fun to practise against.

## 🛠️ Getting Started

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Iqbolshoh/javascript-xo-game.git
cd javascript-xo-game
```

### 2️⃣ Run it

Open `index.html` in any modern browser — that is all.

Prefer a local server? Either of these works:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
# or
npx serve .
```

## 📂 Project Structure

```
javascript-xo-game/
├── index.html          # Page markup: board, result message, Play Again button
├── favicon.ico
├── src/
│   ├── css/
│   │   └── style.css   # Board layout, hover effects, winner animation
│   ├── js/
│   │   └── script.js   # Game state, win/draw checks, computer opponent
│   └── images/         # Screenshots used in this README
├── LICENSE
└── README.md
```

## 🖥 Technologies Used

![HTML](https://img.shields.io/badge/HTML-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black)

## 🤝 Contributing

Contributions are welcome! Ideas that would make the game even better:

- a difficulty switch with an unbeatable (minimax) mode;
- a two-player mode on one device;
- a score counter across rounds.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-idea`.
3. Commit your changes: `git commit -m "Add my idea"`.
4. Push the branch and open a pull request.

## 📜 License

This project is open-source and available under the [MIT License](./LICENSE).

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
