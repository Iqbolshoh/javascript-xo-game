# ❌⭕ JavaScript XO Game

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen?style=flat-square)
![No build step](https://img.shields.io/badge/build-not_needed-lightgrey?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

**JavaScript XO Game** is a classic **Tic-Tac-Toe** you play in the browser against the computer. You are **X**, the computer answers as **O** half a second later: it takes a winning move when it has one, blocks yours, likes the centre and otherwise picks a free cell. The winning line lights up green, a draw is announced, and **Play Again** starts a new round. It is one HTML page, one stylesheet and about 170 lines of **plain JavaScript**, with no framework, no build step and no dependencies. That makes it a small, readable project for learning DOM events and game logic.

![Desktop: X wins](./screenshots/desktop-x-wins.png)

## 📑 Table of Contents

- [Features](#-features)
- [Screenshots](#-screenshots)
- [How to Play](#-how-to-play)
- [How the Computer Thinks](#-how-the-computer-thinks)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Tech Stack](#-tech-stack)
- [Contributing](#-contributing)
- [License](#-license)
- [Connect with Me](#-connect-with-me)

## ✨ Features

- 🎮 **Player vs Computer**: you play **X**, and the computer replies as **O** after 0.5 s.
- 🧠 **Sensible opponent**: it wins when it can, blocks your line, takes the centre and otherwise picks a random cell.
- 🏆 **Winner highlight**: the three winning cells turn green and pop out slightly.
- 🤝 **Draw detection**: a full board with no line ends as *It's a draw!*.
- 🔁 **Play Again**: the button shows up only when a round is over and clears the board in one click.
- 🚫 **No double moves**: filled cells, the computer's turn and a finished game all ignore clicks.
- 📱 **Responsive and touch-friendly**: the board fits phones, and hover effects run only on devices with a mouse.
- ⚡ **Zero dependencies**: open `index.html` and play.

## 📸 Screenshots

All screenshots come from real games played in the browser.

| 🆕 New game | ⏳ Mid-game |
| :---: | :---: |
| ![New game](./screenshots/desktop-start.png) | ![Mid-game](./screenshots/desktop-mid-game.png) |
| 🏆 **X wins** | 🤖 **O wins** |
| ![X wins](./screenshots/desktop-x-wins.png) | ![O wins](./screenshots/desktop-o-wins.png) |
| 🤝 **Draw** | |
| ![Draw](./screenshots/desktop-draw.png) | |

### 📱 Mobile (390 px)

| New game | O wins | Draw |
| :---: | :---: | :---: |
| <img src="./screenshots/mobile-start.png" alt="Mobile: new game" width="220"> | <img src="./screenshots/mobile-o-wins.png" alt="Mobile: O wins" width="220"> | <img src="./screenshots/mobile-draw.png" alt="Mobile: draw" width="220"> |

## 🕹 How to Play

1. ▶️ Open the game. An empty 3 × 3 board appears.
2. ❌ Click or tap any free cell to place your **X**.
3. ⭕ The computer places its **O** half a second later.
4. 🏁 The first player to get three marks in a row, column or diagonal wins. If the board fills up with no line, the round is a draw.
5. 🔁 Press **Play Again** for the next round.

## 🧠 How the Computer Thinks

On every turn the computer goes through this list and plays the first move that fits (`findBestMove()` in `src/js/script.js`):

| Priority | Move |
| :---: | --- |
| 1️⃣ | **Win**: complete its own line of three. |
| 2️⃣ | **Block**: stop the line you are about to complete. |
| 3️⃣ | **Centre**: take the middle cell if it is free. |
| 4️⃣ | **Random**: pick any free cell. |

It does not plan ahead, so a good corner opening with a fork can beat it. That makes it a fair sparring partner rather than an unbeatable one.

## 🚀 Getting Started

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Iqbolshoh/javascript-xo-game.git
cd javascript-xo-game
```

### 2️⃣ Run it

Open `index.html` in any modern browser.

You can also use a local server if you prefer:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
# or
npx serve .
```

## 🗂 Project Structure

```
javascript-xo-game/
├── index.html          # Board container, result message, Play Again button
├── favicon.ico
├── src/
│   ├── css/
│   │   └── style.css   # Board grid, cells, hover (pointer devices only), winner pop
│   └── js/
│       └── script.js   # Turns, win/draw checks, computer opponent, restart
├── screenshots/        # Real gameplay screenshots used in this README
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

- 🌐 **HTML5**: one page with three elements (board, message, button).
- 🎨 **CSS3**: Grid layout, transitions and a mobile breakpoint at 600 px.
- ⚙️ **Vanilla JavaScript (ES6)**: DOM events, `setTimeout` for the computer's turn, no libraries.

## 🤝 Contributing

Contributions are welcome! Here are some ideas:

- 🧮 an unbeatable **minimax** difficulty level;
- 👥 a two-player mode on one device;
- 📊 a score counter across rounds;
- 🔀 letting the computer start every other round.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-idea`.
3. Commit your changes: `git commit -m "Add my idea"`.
4. Push the branch and open a pull request.

## 📄 License

This project is open source under the [MIT License](./LICENSE).

## 📬 Connect with Me

💬 I love meeting new people and talking about tech, business and creative ideas. You can reach me on any of these platforms:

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
