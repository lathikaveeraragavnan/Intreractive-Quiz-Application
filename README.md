Intern ID:CITS3168
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Interactive Quiz Application</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:linear-gradient(135deg,#4facfe,#00f2fe);
    display:flex;
    justify-content:center;
    align-items:center;
    min-height:100vh;
}

.quiz-container{
    background:#fff;
    width:400px;
    padding:25px;
    border-radius:12px;
    box-shadow:0 4px 15px rgba(0,0,0,0.2);
}

h2{
    margin-bottom:20px;
}

.option{
    display:block;
    width:100%;
    margin:10px 0;
    padding:10px;
    border:1px solid #ccc;
    border-radius:6px;
    cursor:pointer;
    background:#f9f9f9;
}

.option:hover{
    background:#e6f7ff;
}

button{
    width:100%;
    padding:10px;
    margin-top:15px;
    border:none;
    border-radius:6px;
    background:#4facfe;
    color:white;
    font-size:16px;
    cursor:pointer;
}

button:hover{
    background:#2196f3;
}

#result{
    text-align:center;
    font-size:20px;
    margin-top:15px;
    font-weight:bold;
}
</style>
</head>
<body>

<div class="quiz-container">
    <h2 id="question">Question</h2>
    <div id="options"></div>
    <button onclick="nextQuestion()">Next</button>
    <div id="result"></div>
</div>

<script>
const quizData = [
{
    question: "What does HTML stand for?",
    options: [
        "Hyper Text Markup Language",
        "High Text Machine Language",
        "Hyper Transfer Markup Language",
        "Home Tool Markup Language"
    ],
    answer: "Hyper Text Markup Language"
},
{
    question: "Which language is used for styling web pages?",
    options: ["HTML","CSS","Python","Java"],
    answer: "CSS"
},
{
    question: "Which language is used for web page interactivity?",
    options: ["C++","Java","JavaScript","SQL"],
    answer: "JavaScript"
},
{
    question: "Which tag is used for the largest heading in HTML?",
    options: ["<h6>","<heading>","<h1>","<head>"],
    answer: "<h1>"
}
];

let currentQuestion = 0;
let score = 0;
let selectedAnswer = "";

function loadQuestion(){
    const q = quizData[currentQuestion];
    document.getElementById("question").innerText = q.question;

    const optionsDiv = document.getElementById("options");
    optionsDiv.innerHTML = "";

    q.options.forEach(option => {
        const btn = document.createElement("button");
        btn.classList.add("option");
        btn.innerText = option;

        btn.onclick = () => {
            selectedAnswer = option;
            document.querySelectorAll(".option").forEach(b =>
                b.style.background = "#f9f9f9"
            );
            btn.style.background = "#b3e5fc";
        };

        optionsDiv.appendChild(btn);
    });
}

function nextQuestion(){
    if(selectedAnswer === quizData[currentQuestion].answer){
        score++;
    }

    selectedAnswer = "";
    currentQuestion++;

    if(currentQuestion < quizData.length){
        loadQuestion();
    } else {
        document.querySelector(".quiz-container").innerHTML = `
            <h2>Quiz Completed!</h2>
            <p id="result">Your Score: ${score} / ${quizData.length}</p>
            <button onclick="location.reload()">Restart Quiz</button>
        `;
    }
}

loadQuestion();
</script>

</body>
</html>
<img width="1918" height="1069" alt="Screenshot 2026-06-25 234140" src="https://github.com/user-attachments/assets/101cd63c-89b8-48c9-86a2-75f0f4d25471" />
<img width="1900" height="1060" alt="Screenshot 2026-06-25 233647" src="https://github.com/user-attachments/assets/08d0b5d6-808d-4160-adba-09ac27c59590" />
