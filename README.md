# 🧠 Interactive Quiz_Web_App

A beautiful, fully functional **Quiz Web Application** built with **HTML, CSS, and JavaScript**.  
It allows users to answer multiple-choice questions, navigate between them, track time, and see results instantly.

## 🚀 Live Demo

🎮 **Try it here:**  
👉 [https://odangomoha.github.io/quiz-app](https://odangomoha.github.io/quiz-app)

> _(If the link doesn’t work yet, see the “Deployment” section below to publish it on GitHub Pages.)_

## 🌟 Features

✅ **Dynamic Question Display** — Randomized answer options per question  
✅ **Next & Previous Navigation** — Move freely between questions  
✅ **Question Number Display** — “Question X of Y” indicator  
✅ **40-Second Countdown Timer** — Automatically switches to next question when time runs out  
✅ **Score Display** — See your total correct answers  
✅ **Incorrect Answer Review** — Check your mistakes and correct answers  
✅ **Retry Option** — Restart the quiz anytime  
✅ **Responsive Design** — Works beautifully on desktop and mobile

## 🖥️ Demo Preview

| Quiz Screen | Result Screen | Review Screen |
|--------------|----------------|----------------|
| ![Quiz Screen](assets/quiz-screen.png) | ![Result Screen](assets/result-screen.png) | ![Review Screen](assets/review-screen.png) |

> _(You can add screenshots to an `/assets` folder later if you want to display them here.)_

## 📁 Project Structure

```
quiz-app/
│
├── index.html        # Main HTML structure
├── style.css         # App styling
├── script.js         # Core logic (questions, timer, navigation)
└── README.md         # Documentation
```

## ⚙️ Installation

1. **Clone or download** this repository:
   ```bash
   git clone https://github.com/odangomoha/quiz-app.git
   ```

2. **Open the project folder**:
   ```bash
   cd quiz-app
   ```

3. **Run locally** by opening `index.html` in your browser.

## 🚀 Deployment (GitHub Pages)

To make your quiz playable online:

1. Go to your GitHub repo: **Settings → Pages**  
2. Under “Branch,” select **main** (or `master`) and `/ (root)` folder  
3. Click **Save**  
4. Wait a few seconds — your quiz will be live at:
   ```
   https://yourusername.github.io/quiz-app
   ```
   (For you, it will be 👉 **https://odangomoha.github.io/quiz-app**)

## 🧩 How It Works

1. Each question loads with four answer options.  
2. A **40-second countdown** starts automatically.  
3. If time expires, the quiz jumps to the next question.  
4. After the last question, your score and incorrect answers are shown.  
5. You can retry or view all correct answers.

## 🎨 Technologies Used

- **HTML5** – Structure  
- **CSS3** – Styling and layout  
- **JavaScript (ES6)** – Logic, interactivity, and timing

## 🧑‍💻 Developer Notes

You can easily **add or edit questions** in the `quizData` array inside `script.js`:

```js
{
  question: "Your question text here",
  options: ["Option 1", "Option 2", "Option 3", "Option 4"],
  answer: "Correct Option"
}
```

## 🏁 License

This project is **open-source** and free to use for learning or customization.  
You may modify and distribute it with proper credit.

## 👤 Author

**Odang Omoha**  
📧 Email: [odangomoha61@gmail.com](mailto:odangomoha61@gmail.com)  
🌐 GitHub: [https://github.com/odangomoha](https://github.com/odangomoha)


> “Learning is fun when it’s interactive — keep quizzing yourself!”
