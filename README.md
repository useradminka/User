<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Multi-Level Test</title>

<style>
body {
  background: #111;
  color: #fff;
  font-family: sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

.container {
  max-width: 500px;
  width: 100%;
}

button {
  margin-top: 10px;
  padding: 10px;
  width: 100%;
  border: none;
  background: #fff;
  color: #000;
  cursor: pointer;
}

</style>
</head>
<body>

<div class="container">
  <h2 id="question">Savol...</h2>
  <div id="answers"></div>
  <p id="result"></p>
</div>

<script>
const questions = [
  {
    q: "HTML nima?",
    level: "easy",
    answers: ["Dasturlash tili", "Markup tili", "Server", "Database"],
    correct: 1
  },
  {
    q: "CSS nima qiladi?",
    level: "easy",
    answers: ["Backend", "Style beradi", "Server yaratadi", "API"],
    correct: 1
  },
  {
    q: "JavaScript nima?",
    level: "medium",
    answers: ["Database", "Til", "Server", "OS"],
    correct: 1
  },
  {
    q: "Closure nima?",
    level: "hard",
    answers: ["Funksiya", "Scope xususiyati", "API", "Loop"],
    correct: 1
  }
];

let current = 0;
let score = 0;

function loadQuestion() {
  let q = questions[current];
  document.getElementById("question").innerText = q.q;

  let answersDiv = document.getElementById("answers");
  answersDiv.innerHTML = "";

  q.answers.forEach((ans, i) => {
    let btn = document.createElement("button");
    btn.innerText = ans;
    btn.onclick = () => checkAnswer(i);
    answersDiv.appendChild(btn);
  });
}

function checkAnswer(i) {
  if (i === questions[current].correct) {
    score++;
  }

  current++;

  if (current < questions.length) {
    loadQuestion();
  } else {
    showResult();
  }
}

function showResult() {
  let level = "";

  if (score <= 1) level = "Beginner";
  else if (score <= 3) level = "Intermediate";
  else level = "Advanced";

  document.querySelector(".container").innerHTML =
    `<h2>Natija: ${level}</h2><p>Ball: ${score}</p>`;
}

loadQuestion();
</script>

</body>
</html>
