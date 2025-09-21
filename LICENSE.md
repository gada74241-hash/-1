<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>مسابقة الرياضيات للصف السادس</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font-awesome for icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Tajawal', sans-serif;
            background: linear-gradient(135deg, #71b7e6, #9b59b6);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            color: #fff;
            overflow: hidden;
        }

        .quiz-container {
            width: 90%;
            max-width: 600px;
            background: rgba(255, 255, 255, 0.2);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 2.5rem;
            box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.37);
            border: 1px solid rgba(255, 255, 255, 0.18);
            text-align: center;
            transform: scale(0.9);
            opacity: 0;
            animation: fadeIn 0.8s forwards;
        }

        @keyframes fadeIn {
            to {
                transform: scale(1);
                opacity: 1;
            }
        }

        .question-box {
            background-color: #fff;
            color: #333;
            padding: 1.5rem;
            border-radius: 15px;
            margin-bottom: 1.5rem;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
        }

        .question-text {
            font-size: 1.5rem;
            font-weight: bold;
            margin-bottom: 1rem;
        }

        .options-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 1rem;
        }

        .option-button {
            background-color: #f0f4f8;
            color: #333;
            padding: 1rem;
            border-radius: 12px;
            font-size: 1.1rem;
            font-weight: 500;
            cursor: pointer;
            transition: transform 0.2s, background-color 0.2s;
        }

        .option-button:hover {
            transform: translateY(-5px);
            background-color: #e2e8f0;
        }

        .option-button.correct {
            background-color: #2ecc71;
            color: #fff;
            animation: pulseCorrect 0.5s;
        }

        .option-button.wrong {
            background-color: #e74c3c;
            color: #fff;
            animation: shakeWrong 0.5s;
        }

        .next-button {
            background-color: #8e44ad;
            color: #fff;
            padding: 1rem 2rem;
            border-radius: 15px;
            font-size: 1.2rem;
            font-weight: bold;
            cursor: pointer;
            transition: background-color 0.3s;
        }

        .next-button:hover {
            background-color: #9b59b6;
        }

        .result-box {
            background-color: #fff;
            color: #333;
            padding: 2rem;
            border-radius: 15px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
            text-align: center;
        }

        .result-text {
            font-size: 2rem;
            font-weight: bold;
            margin-bottom: 1rem;
        }

        .score-text {
            font-size: 1.5rem;
            margin-bottom: 1.5rem;
        }

        .restart-button {
            background-color: #3498db;
            color: #fff;
            padding: 0.8rem 1.5rem;
            border-radius: 12px;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            transition: background-color 0.3s;
        }

        .restart-button:hover {
            background-color: #5dade2;
        }
        
        .animated-bg {
            position: absolute;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            z-index: -1;
            overflow: hidden;
        }
        .animated-bg div {
            position: absolute;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            animation: move-bg 15s infinite ease-in-out;
            opacity: 0.5;
        }

        @keyframes move-bg {
            0% { transform: translate(0, 0) scale(1); }
            25% { transform: translate(100px, -50px) scale(1.2); }
            50% { transform: translate(-100px, 150px) scale(0.8); }
            75% { transform: translate(50px, -100px) scale(1.1); }
            100% { transform: translate(0, 0) scale(1); }
        }

        .animated-bg div:nth-child(1) { width: 60px; height: 60px; left: 10%; top: 20%; animation-delay: 0s; }
        .animated-bg div:nth-child(2) { width: 120px; height: 120px; left: 30%; top: 60%; animation-delay: 2s; }
        .animated-bg div:nth-child(3) { width: 80px; height: 80px; left: 70%; top: 30%; animation-delay: 4s; }
        .animated-bg div:nth-child(4) { width: 100px; height: 100px; left: 85%; top: 75%; animation-delay: 6s; }
        .animated-bg div:nth-child(5) { width: 50px; height: 50px; left: 5%; top: 80%; animation-delay: 8s; }
        .animated-bg div:nth-child(6) { width: 90px; height: 90px; left: 50%; top: 10%; animation-delay: 10s; }
    </style>
</head>
<body dir="rtl">
    <div class="animated-bg">
        <div></div>
        <div></div>
        <div></div>
        <div></div>
        <div></div>
        <div></div>
    </div>
    
    <div id="quiz-container" class="quiz-container">
        <h1 class="text-3xl font-extrabold mb-6">مسابقة الرياضيات للصف السادس</h1>

        <div id="welcome-screen" class="p-6">
            <p class="text-lg mb-8">اختبر معلوماتك في المضاعفات، العوامل، والأعداد الأولية!</p>
            <button id="start-button" class="bg-indigo-600 text-white font-bold py-3 px-8 rounded-full shadow-lg hover:bg-indigo-700 transition duration-300">
                ابدأ المسابقة
            </button>
        </div>

        <div id="question-screen" class="hidden">
            <div class="question-box">
                <p id="question-text" class="question-text"></p>
            </div>
            <div id="options-container" class="options-grid"></div>
        </div>

        <div id="next-container" class="hidden mt-4">
            <button id="next-button" class="next-button">
                السؤال التالي <i class="fa fa-arrow-left mr-2"></i>
            </button>
        </div>
        
        <div id="result-screen" class="hidden">
            <div class="result-box">
                <p id="result-message" class="result-text">لقد أكملت المسابقة!</p>
                <p id="final-score" class="score-text"></p>
                <button id="restart-button" class="restart-button mt-4">
                    إعادة اللعب <i class="fa fa-redo ml-2"></i>
                </button>
            </div>
        </div>
    </div>

    <script>
        // Array of questions covering multiples, factors, and prime numbers.
        const questions = [
            {
                type: "multiples",
                question: "أي من الأعداد التالية هو من مضاعفات العدد 7؟",
                options: ["13", "21", "25", "30"],
                answer: "21"
            },
            {
                type: "factors",
                question: "ما هي عوامل العدد 12؟",
                options: ["1, 2, 4, 6", "1, 2, 3, 4, 6, 12", "3, 4, 6", "1, 12"],
                answer: "1, 2, 3, 4, 6, 12"
            },
            {
                type: "prime",
                question: "أي من الأعداد التالية هو عدد أولي؟",
                options: ["4", "9", "11", "15"],
                answer: "11"
            },
            {
                type: "multiples",
                question: "ما هو المضاعف المشترك الأصغر للعددين 3 و 5؟",
                options: ["10", "15", "18", "20"],
                answer: "15"
            },
            {
                type: "factors",
                question: "ما هو العامل المشترك الأكبر للعددين 8 و 16؟",
                options: ["2", "4", "8", "16"],
                answer: "8"
            },
            {
                type: "prime",
                question: "أي من الأعداد التالية ليس عددًا أوليًا؟",
                options: ["2", "7", "17", "21"],
                answer: "21"
            }
        ];

        let currentQuestionIndex = 0;
        let score = 0;
        let isAnswerSelected = false;

        const startButton = document.getElementById('start-button');
        const nextButton = document.getElementById('next-button');
        const restartButton = document.getElementById('restart-button');
        
        const welcomeScreen = document.getElementById('welcome-screen');
        const questionScreen = document.getElementById('question-screen');
        const nextContainer = document.getElementById('next-container');
        const resultScreen = document.getElementById('result-screen');
        
        const questionText = document.getElementById('question-text');
        const optionsContainer = document.getElementById('options-container');
        const finalScoreText = document.getElementById('final-score');

        // Function to display the current question
        function showQuestion() {
            // Hide next button and reset state
            nextContainer.classList.add('hidden');
            isAnswerSelected = false;
            
            // Get the current question object
            const currentQuestion = questions[currentQuestionIndex];
            
            // Update question text and clear previous options
            questionText.textContent = currentQuestion.question;
            optionsContainer.innerHTML = '';
            
            // Create buttons for each option
            currentQuestion.options.forEach(option => {
                const button = document.createElement('button');
                button.textContent = option;
                button.classList.add('option-button');
                button.addEventListener('click', () => selectAnswer(option, currentQuestion.answer));
                optionsContainer.appendChild(button);
            });
        }

        // Function to handle the user's answer selection
        function selectAnswer(selectedOption, correctAnswer) {
            // Do nothing if an answer has already been selected
            if (isAnswerSelected) return;
            isAnswerSelected = true;
            
            const buttons = optionsContainer.querySelectorAll('.option-button');
            let isCorrect = selectedOption === correctAnswer;
            
            // Loop through all options to apply correct/wrong styles
            buttons.forEach(button => {
                if (button.textContent === correctAnswer) {
                    button.classList.add('correct');
                } else if (button.textContent === selectedOption) {
                    button.classList.add('wrong');
                }
            });

            // Update score if the answer is correct
            if (isCorrect) {
                score++;
            }
            
            // Show the next question button
            nextContainer.classList.remove('hidden');
        }

        // Function to advance to the next question or show the results
        function nextQuestion() {
            currentQuestionIndex++;
            if (currentQuestionIndex < questions.length) {
                showQuestion();
            } else {
                showResults();
            }
        }

        // Function to display the final results
        function showResults() {
            questionScreen.classList.add('hidden');
            nextContainer.classList.add('hidden');
            resultScreen.classList.remove('hidden');
            finalScoreText.textContent = `لقد حصلت على ${score} من أصل ${questions.length} نقاط!`;
        }

        // Function to restart the quiz
        function restartQuiz() {
            currentQuestionIndex = 0;
            score = 0;
            resultScreen.classList.add('hidden');
            welcomeScreen.classList.remove('hidden');
        }

        // Event listeners for buttons
        startButton.addEventListener('click', () => {
            welcomeScreen.classList.add('hidden');
            questionScreen.classList.remove('hidden');
            showQuestion();
        });

        nextButton.addEventListener('click', nextQuestion);
        restartButton.addEventListener('click', restartQuiz);

        // Initial setup for the welcome screen
        document.addEventListener('DOMContentLoaded', () => {
            // Ensure the initial state is correct
            welcomeScreen.classList.remove('hidden');
            questionScreen.classList.add('hidden');
            nextContainer.classList.add('hidden');
            resultScreen.classList.add('hidden');
        });
    </script>
</body>
</html>
