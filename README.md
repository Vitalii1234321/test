<!DOCTYPE html>
<html lang="uk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
    <title>Квест "Кохана таємниця" - День святого Валентина</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #ff4d6d;
            --secondary: #ff8fa3;
            --accent: #c9184a;
            --dark: #590d22;
            --light: #fff0f3;
            --purple: #9d4edd;
        }

        body {
            background: linear-gradient(135deg, var(--dark) 0%, #800f2f 50%, var(--primary) 100%);
            color: white;
            min-height: 100vh;
            overflow-x: hidden;
            padding: 20px;
            padding-top: env(safe-area-inset-top);
            padding-bottom: env(safe-area-inset-bottom);
        }

        .screen {
            display: none;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            min-height: calc(100vh - 40px);
            flex-direction: column;
            justify-content: center;
            animation: fadeIn 0.8s ease-out;
        }

        .active-screen {
            display: flex;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        h1 {
            font-size: 2.5rem;
            margin-bottom: 1.5rem;
            text-align: center;
            text-shadow: 0 0 10px rgba(255, 255, 255, 0.3);
            color: var(--light);
        }

        h2 {
            font-size: 2rem;
            margin-bottom: 1rem;
            color: var(--secondary);
            text-align: center;
        }

        h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: var(--light);
        }

        p {
            font-size: 1.2rem;
            line-height: 1.6;
            margin-bottom: 1.5rem;
            text-align: center;
        }

        .heart-icon {
            color: var(--primary);
            text-shadow: 0 0 10px var(--primary);
        }

        .btn {
            background: linear-gradient(to right, var(--primary), var(--accent));
            color: white;
            border: none;
            padding: 16px 32px;
            font-size: 1.2rem;
            border-radius: 50px;
            cursor: pointer;
            margin: 10px auto;
            display: block;
            width: 100%;
            max-width: 300px;
            text-align: center;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
            font-weight: bold;
            letter-spacing: 1px;
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(0, 0, 0, 0.3);
            background: linear-gradient(to right, var(--accent), var(--primary));
        }

        .btn:active {
            transform: translateY(1px);
        }

        .game-container {
            background-color: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 25px;
            margin: 20px 0;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        /* Стилі для меню гри */
        .game-menu {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 20px;
            margin: 30px 0;
        }

        .menu-item {
            background: rgba(255, 255, 255, 0.15);
            border-radius: 15px;
            padding: 25px 15px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
            border: 2px solid transparent;
        }

        .menu-item:hover {
            background: rgba(255, 255, 255, 0.25);
            transform: translateY(-5px);
            border-color: var(--secondary);
        }

        .menu-item i {
            font-size: 2.5rem;
            margin-bottom: 15px;
            color: var(--light);
        }

        .menu-item span {
            font-size: 1.3rem;
            font-weight: bold;
        }

        /* Стилі для індикатора прогресу */
        .progress-container {
            margin: 20px 0;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .progress-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            width: 70px;
        }

        .progress-circle {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background-color: rgba(255, 255, 255, 0.2);
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 8px;
            font-weight: bold;
        }

        .progress-circle.completed {
            background-color: var(--primary);
        }

        .progress-label {
            font-size: 0.9rem;
            text-align: center;
        }

        /* Стилі для гри "Знайди пару" */
        .memory-game {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
            margin: 20px 0;
        }

        .memory-card {
            aspect-ratio: 1;
            background-color: var(--purple);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            cursor: pointer;
            transform-style: preserve-3d;
            transition: transform 0.5s;
            position: relative;
        }

        .memory-card.flipped {
            transform: rotateY(180deg);
            background-color: var(--primary);
        }

        .memory-card .card-front,
        .memory-card .card-back {
            position: absolute;
            width: 100%;
            height: 100%;
            backface-visibility: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 10px;
        }

        .memory-card .card-front {
            background-color: var(--purple);
            transform: rotateY(180deg);
        }

        .memory-card .card-back {
            background-color: var(--dark);
            color: white;
        }

        /* Стилі для гри "Збери серця" */
        .hearts-container {
            position: relative;
            height: 300px;
            border: 2px dashed rgba(255, 255, 255, 0.3);
            border-radius: 15px;
            margin: 20px 0;
            overflow: hidden;
        }

        .heart {
            position: absolute;
            font-size: 2rem;
            color: var(--primary);
            cursor: pointer;
            transition: transform 0.3s;
        }

        .heart:hover {
            transform: scale(1.2);
        }

        .game-stats {
            display: flex;
            justify-content: space-between;
            margin-top: 20px;
            font-size: 1.2rem;
        }

        /* Стилі для гри "Вгадай число" */
        .number-input {
            width: 100%;
            padding: 15px;
            font-size: 1.5rem;
            text-align: center;
            border-radius: 15px;
            border: 2px solid var(--secondary);
            background-color: rgba(255, 255, 255, 0.1);
            color: white;
            margin: 20px 0;
        }

        .number-input:focus {
            outline: none;
            border-color: var(--primary);
        }

        .hint-box {
            background-color: rgba(255, 255, 255, 0.1);
            padding: 15px;
            border-radius: 10px;
            margin: 20px 0;
            font-style: italic;
        }

        /* Стилі для гри "Склади слово" */
        .word-scramble {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 10px;
            margin: 20px 0;
        }

        .letter {
            background-color: var(--secondary);
            color: var(--dark);
            width: 60px;
            height: 60px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            font-weight: bold;
            cursor: grab;
            user-select: none;
        }

        .letter.dragging {
            opacity: 0.7;
        }

        .word-slots {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 10px;
            margin: 30px 0;
        }

        .slot {
            width: 60px;
            height: 60px;
            border-radius: 10px;
            background-color: rgba(255, 255, 255, 0.1);
            border: 2px dashed rgba(255, 255, 255, 0.3);
        }

        .slot.filled {
            background-color: rgba(255, 77, 109, 0.3);
            border: 2px solid var(--primary);
        }

        /* Фінальний екран */
        .final-invitation {
            background: linear-gradient(135deg, rgba(157, 78, 221, 0.3), rgba(255, 77, 109, 0.3));
            border-radius: 20px;
            padding: 30px;
            text-align: center;
            margin: 20px 0;
            animation: pulse 2s infinite alternate;
        }

        @keyframes pulse {
            from { box-shadow: 0 0 20px rgba(255, 77, 109, 0.3); }
            to { box-shadow: 0 0 40px rgba(255, 77, 109, 0.6); }
        }

        .final-invitation i {
            font-size: 4rem;
            margin-bottom: 20px;
            color: var(--primary);
        }

        /* Адаптивність для iPhone XS */
        @media screen and (max-width: 400px) {
            .game-menu {
                grid-template-columns: 1fr;
                gap: 15px;
            }
            
            .memory-game {
                grid-template-columns: repeat(3, 1fr);
            }
            
            h1 {
                font-size: 2rem;
            }
            
            h2 {
                font-size: 1.7rem;
            }
            
            .menu-item {
                padding: 20px 10px;
            }
            
            .letter, .slot {
                width: 50px;
                height: 50px;
                font-size: 1.7rem;
            }
        }

        /* Для більш вузьких екранів */
        @media screen and (max-height: 700px) {
            .screen {
                padding: 10px;
            }
            
            h1 {
                font-size: 2rem;
                margin-bottom: 1rem;
            }
            
            .hearts-container {
                height: 200px;
            }
        }

        /* Підтримка safe area для iPhone X+ */
        @supports (padding-top: env(safe-area-inset-top)) {
            body {
                padding-top: calc(20px + env(safe-area-inset-top));
                padding-left: calc(20px + env(safe-area-inset-left));
                padding-right: calc(20px + env(safe-area-inset-right));
                padding-bottom: calc(20px + env(safe-area-inset-bottom));
            }
        }
    </style>
</head>
<body>
    <!-- Вступний екран -->
    <div id="intro-screen" class="screen active-screen">
        <div class="game-container">
            <h1><i class="fas fa-heart heart-icon"></i> Кохана таємниця <i class="fas fa-heart heart-icon"></i></h1>
            <p>Вітаю тебе у фантастичному квесті, створеному для Дня святого Валентина!</p>
            <p>Тобі належить пройти через 4 випробування кохання, щоб розкрити таємницю цього особливого дня та отримати особливе запрошення.</p>
            <p>Готовий/готова розпочати цей незабутній шлях?</p>
            
            <div class="progress-container">
                <div class="progress-item">
                    <div class="progress-circle">1</div>
                    <div class="progress-label">Пара</div>
                </div>
                <div class="progress-item">
                    <div class="progress-circle">2</div>
                    <div class="progress-label">Серця</div>
                </div>
                <div class="progress-item">
                    <div class="progress-circle">3</div>
                    <div class="progress-label">Число</div>
                </div>
                <div class="progress-item">
                    <div class="progress-circle">4</div>
                    <div class="progress-label">Слово</div>
                </div>
            </div>
            
            <button id="start-btn" class="btn">Розпочати квест!</button>
        </div>
    </div>

    <!-- Головне меню -->
    <div id="menu-screen" class="screen">
        <div class="game-container">
            <h2>Вибери випробування кохання</h2>
            <p>Пройди всі 4 гри, щоб розкрити таємницю і отримати особливе запрошення!</p>
            
            <div class="game-menu">
                <div class="menu-item" data-game="1">
                    <i class="fas fa-heartbeat"></i>
                    <span>Знайди пару</span>
                </div>
                <div class="menu-item" data-game="2">
                    <i class="fas fa-heart"></i>
                    <span>Збери серця</span>
                </div>
                <div class="menu-item" data-game="3">
                    <i class="fas fa-dice"></i>
                    <span>Вгадай число</span>
                </div>
                <div class="menu-item" data-game="4">
                    <i class="fas fa-font"></i>
                    <span>Склади слово</span>
                </div>
            </div>
            
            <div class="progress-container">
                <div class="progress-item">
                    <div id="progress1" class="progress-circle">1</div>
                    <div class="progress-label">Пара</div>
                </div>
                <div class="progress-item">
                    <div id="progress2" class="progress-circle">2</div>
                    <div class="progress-label">Серця</div>
                </div>
                <div class="progress-item">
                    <div id="progress3" class="progress-circle">3</div>
                    <div class="progress-label">Число</div>
                </div>
                <div class="progress-item">
                    <div id="progress4" class="progress-circle">4</div>
                    <div class="progress-label">Слово</div>
                </div>
            </div>
            
            <button id="final-btn" class="btn" style="display: none;">Отримати запрошення!</button>
            <button id="back-to-menu-btn" class="btn" style="background: var(--dark);">На головну</button>
        </div>
    </div>

    <!-- Гра 1: Знайди пару -->
    <div id="game1-screen" class="screen">
        <div class="game-container">
            <h2>Знайди пару сердець</h2>
            <p>Знайди всі пари однакових сердець. Це символізує пошук своєї ідеальної половинки!</p>
            
            <div class="memory-game" id="memory-game">
                <!-- Картки будуть додані через JavaScript -->
            </div>
            
            <div class="game-stats">
                <div>Знайдено пар: <span id="pairs-found">0</span> / 8</div>
                <div>Спроби: <span id="attempts">0</span></div>
            </div>
            
            <button id="game1-back" class="btn">Повернутися до меню</button>
        </div>
    </div>

    <!-- Гра 2: Збери серця -->
    <div id="game2-screen" class="screen">
        <div class="game-container">
            <h2>Збери серця кохання</h2>
            <p>Клікай на серця, які з'являються на екрані. Збери 15 сердець за 30 секунд!</p>
            
            <div class="hearts-container" id="hearts-container">
                <!-- Серця будуть додані через JavaScript -->
            </div>
            
            <div class="game-stats">
                <div>Зібрано сердець: <span id="hearts-collected">0</span> / 15</div>
                <div>Залишилось часу: <span id="time-left">30</span> сек</div>
            </div>
            
            <button id="game2-back" class="btn">Повернутися до меню</button>
        </div>
    </div>

    <!-- Гра 3: Вгадай число -->
    <div id="game3-screen" class="screen">
        <div class="game-container">
            <h2>Вгадай число кохання</h2>
            <p>Я загадав число від 1 до 100, пов'язане з Днем святого Валентина. Вгадай його за мінімальну кількість спроб!</p>
            
            <div class="hint-box">
                <p>Підказка: Це число символізує відсоток щастя, яке дарує кохання</p>
            </div>
            
            <input type="number" min="1" max="100" class="number-input" id="number-input" placeholder="Введіть число від 1 до 100">
            
            <button id="guess-btn" class="btn">Перевірити число</button>
            
            <div id="game3-feedback" style="text-align: center; margin: 20px 0; min-height: 60px;"></div>
            
            <div class="game-stats">
                <div>Кількість спроб: <span id="guess-count">0</span></div>
                <div>Попереднє число: <span id="last-guess">-</span></div>
            </div>
            
            <button id="game3-back" class="btn">Повернутися до меню</button>
        </div>
    </div>

    <!-- Гра 4: Склади слово -->
    <div id="game4-screen" class="screen">
        <div class="game-container">
            <h2>Склади слово кохання</h2>
            <p>Перетягни букви в правильному порядку, щоб скласти слово, яке описує найсильніше почуття!</p>
            
            <div class="word-slots" id="word-slots">
                <!-- Слоти для букв будуть додані через JavaScript -->
            </div>
            
            <div class="word-scramble" id="word-scramble">
                <!-- Букви будуть додані через JavaScript -->
            </div>
            
            <div id="game4-feedback" style="text-align: center; margin: 20px 0; min-height: 60px;"></div>
            
            <button id="game4-back" class="btn">Повернутися до меню</button>
        </div>
    </div>

    <!-- Фінальне запрошення -->
    <div id="final-screen" class="screen">
        <div class="game-container">
            <div class="final-invitation">
                <i class="fas fa-heart"></i>
                <h2>Вітаю з завершенням квесту!</h2>
                <p>Ти успішно пройшов/пройшла всі випробування кохання і довів/довела свою готовність до цього прекрасного свята.</p>
                <p>За це ти отримуєш особливе запрошення на незабутнє побачення в День святого Валентина!</p>
                <p>Чекаю на тебе 14 лютого о 19:00 в найромантичнішому місці нашого міста.</p>
                <p>Не забудь захопити з собою посмішку та гарний настрій!</p>
                <p style="font-size: 1.5rem; margin-top: 30px;">З любов'ю,<br>Твій таємний захисник/захистниця ❤️</p>
            </div>
            
            <button id="restart-btn" class="btn">Почати квест знову</button>
        </div>
    </div>

    <script>
        // Глобальні змінні для стану гри
        const gameState = {
            completedGames: [false, false, false, false],
            currentScreen: 'intro'
        };

        // Елементи екранів
        const screens = {
            intro: document.getElementById('intro-screen'),
            menu: document.getElementById('menu-screen'),
            game1: document.getElementById('game1-screen'),
            game2: document.getElementById('game2-screen'),
            game3: document.getElementById('game3-screen'),
            game4: document.getElementById('game4-screen'),
            final: document.getElementById('final-screen')
        };

        // Кнопки навігації
        document.getElementById('start-btn').addEventListener('click', () => showScreen('menu'));
        document.getElementById('back-to-menu-btn').addEventListener('click', () => showScreen('menu'));
        
        // Кнопки повернення з ігор
        document.getElementById('game1-back').addEventListener('click', () => showScreen('menu'));
        document.getElementById('game2-back').addEventListener('click', () => showScreen('menu'));
        document.getElementById('game3-back').addEventListener('click', () => showScreen('menu'));
        document.getElementById('game4-back').addEventListener('click', () => showScreen('menu'));
        
        // Кнопка фіналу
        document.getElementById('final-btn').addEventListener('click', () => showScreen('final'));
        document.getElementById('restart-btn').addEventListener('click', restartGame);

        // Кнопки вибору гри в меню
        document.querySelectorAll('.menu-item').forEach(item => {
            item.addEventListener('click', function() {
                const gameNum = parseInt(this.getAttribute('data-game'));
                showScreen(`game${gameNum}`);
            });
        });

        // Функція для перемикання екранів
        function showScreen(screenName) {
            // Ховаємо всі екрани
            Object.values(screens).forEach(screen => {
                screen.classList.remove('active-screen');
            });
            
            // Показуємо потрібний екран
            screens[screenName].classList.add('active-screen');
            gameState.currentScreen = screenName;
            
            // Ініціалізуємо гру, якщо потрібно
            if (screenName.startsWith('game')) {
                const gameNum = parseInt(screenName.replace('game', ''));
                initGame(gameNum);
            }
            
            // Оновлюємо прогрес у меню
            updateProgress();
            
            // Перевіряємо, чи всі ігри пройдені
            checkAllGamesCompleted();
        }

        // Функція для оновлення індикатора прогресу
        function updateProgress() {
            for (let i = 0; i < 4; i++) {
                const progressCircle = document.getElementById(`progress${i+1}`);
                if (gameState.completedGames[i]) {
                    progressCircle.classList.add('completed');
                    progressCircle.innerHTML = '<i class="fas fa-check"></i>';
                } else {
                    progressCircle.classList.remove('completed');
                    progressCircle.textContent = i+1;
                }
            }
        }

        // Перевірка, чи всі ігри пройдені
        function checkAllGamesCompleted() {
            const allCompleted = gameState.completedGames.every(game => game);
            const finalBtn = document.getElementById('final-btn');
            
            if (allCompleted) {
                finalBtn.style.display = 'block';
            } else {
                finalBtn.style.display = 'none';
            }
        }

        // Рестарт гри
        function restartGame() {
            gameState.completedGames = [false, false, false, false];
            updateProgress();
            showScreen('intro');
        }

        // Ініціалізація гри за номером
        function initGame(gameNum) {
            switch(gameNum) {
                case 1: initMemoryGame(); break;
                case 2: initHeartsGame(); break;
                case 3: initNumberGame(); break;
                case 4: initWordGame(); break;
            }
        }

        // ================== ГРА 1: Знайди пару ==================
        function initMemoryGame() {
            // Якщо гра вже пройдена, не переініціалізовуємо
            if (gameState.completedGames[0]) return;
            
            const memoryGame = document.getElementById('memory-game');
            memoryGame.innerHTML = '';
            
            // Масив іконок для гри (8 пар)
            const icons = [
                'fas fa-heart', 'fas fa-heart',
                'fas fa-heartbeat', 'fas fa-heartbeat',
                'fas fa-kiss-wink-heart', 'fas fa-kiss-wink-heart',
                'fas fa-heart-broken', 'fas fa-heart-broken',
                'fas fa-star', 'fas fa-star',
                'fas fa-gem', 'fas fa-gem',
                'fas fa-crown', 'fas fa-crown',
                'fas fa-dove', 'fas fa-dove'
            ];
            
            // Перемішуємо іконки
            const shuffledIcons = shuffleArray([...icons]);
            
            // Створюємо картки
            shuffledIcons.forEach((icon, index) => {
                const card = document.createElement('div');
                card.className = 'memory-card';
                card.dataset.icon = icon;
                card.dataset.index = index;
                
                const cardFront = document.createElement('div');
                cardFront.className = 'card-front';
                cardFront.innerHTML = `<i class="${icon}"></i>`;
                
                const cardBack = document.createElement('div');
                cardBack.className = 'card-back';
                cardBack.innerHTML = '<i class="fas fa-question"></i>';
                
                card.appendChild(cardFront);
                card.appendChild(cardBack);
                card.addEventListener('click', flipCard);
                
                memoryGame.appendChild(card);
            });
            
            // Скидаємо статистику
            document.getElementById('pairs-found').textContent = '0';
            document.getElementById('attempts').textContent = '0';
            
            // Змінні для логіки гри
            let firstCard = null;
            let secondCard = null;
            let lockBoard = false;
            let pairsFound = 0;
            let attempts = 0;
            
            function flipCard() {
                if (lockBoard || this === firstCard || this.classList.contains('flipped')) return;
                
                this.classList.add('flipped');
                
                if (!firstCard) {
                    firstCard = this;
                    return;
                }
                
                secondCard = this;
                attempts++;
                document.getElementById('attempts').textContent = attempts;
                lockBoard = true;
                
                checkForMatch();
            }
            
            function checkForMatch() {
                const isMatch = firstCard.dataset.icon === secondCard.dataset.icon;
                
                if (isMatch) {
                    disableCards();
                    pairsFound++;
                    document.getElementById('pairs-found').textContent = pairsFound;
                    
                    // Перевіряємо, чи гра завершена
                    if (pairsFound === 8) {
                        gameState.completedGames[0] = true;
                        updateProgress();
                        setTimeout(() => {
                            alert('Вітаю! Ти знайшов/знайшла всі пари!');
                            showScreen('menu');
                        }, 500);
                    }
                } else {
                    unflipCards();
                }
            }
            
            function disableCards() {
                firstCard.removeEventListener('click', flipCard);
                secondCard.removeEventListener('click', flipCard);
                resetBoard();
            }
            
            function unflipCards() {
                setTimeout(() => {
                    firstCard.classList.remove('flipped');
                    secondCard.classList.remove('flipped');
                    resetBoard();
                }, 1000);
            }
            
            function resetBoard() {
                [firstCard, secondCard, lockBoard] = [null, null, false];
            }
        }

        // ================== ГРА 2: Збери серця ==================
        function initHeartsGame() {
            // Якщо гра вже пройдена, не переініціалізовуємо
            if (gameState.completedGames[1]) return;
            
            const heartsContainer = document.getElementById('hearts-container');
            heartsContainer.innerHTML = '';
            
            // Скидаємо статистику
            document.getElementById('hearts-collected').textContent = '0';
            document.getElementById('time-left').textContent = '30';
            
            let heartsCollected = 0;
            let timeLeft = 30;
            let gameInterval;
            
            // Функція створення серця
            function createHeart() {
                const heart = document.createElement('div');
                heart.className = 'heart';
                heart.innerHTML = '<i class="fas fa-heart"></i>';
                
                // Випадкова позиція
                const x = Math.random() * (heartsContainer.clientWidth - 40);
                const y = Math.random() * (heartsContainer.clientHeight - 40);
                
                heart.style.left = `${x}px`;
                heart.style.top = `${y}px`;
                
                // Додаємо обробник кліку
                heart.addEventListener('click', () => {
                    heartsCollected++;
                    document.getElementById('hearts-collected').textContent = heartsCollected;
                    
                    // Анімація зникнення
                    heart.style.transform = 'scale(0)';
                    setTimeout(() => heart.remove(), 300);
                    
                    // Перевіряємо, чи гра завершена
                    if (heartsCollected >= 15) {
                        clearInterval(gameInterval);
                        gameState.completedGames[1] = true;
                        updateProgress();
                        setTimeout(() => {
                            alert('Вітаю! Ти зібрав/зібрала достатньо сердець!');
                            showScreen('menu');
                        }, 500);
                    }
                });
                
                heartsContainer.appendChild(heart);
                
                // Автоматичне видалення через 3 секунди
                setTimeout(() => {
                    if (heart.parentNode) {
                        heart.style.opacity = '0';
                        setTimeout(() => heart.remove(), 500);
                    }
                }, 3000);
            }
            
            // Таймер гри
            function updateTimer() {
                timeLeft--;
                document.getElementById('time-left').textContent = timeLeft;
                
                if (timeLeft <= 0) {
                    clearInterval(gameInterval);
                    alert('Час вийшов! Спробуй ще раз.');
                    showScreen('menu');
                }
            }
            
            // Запускаємо гру
            gameInterval = setInterval(() => {
                createHeart();
                updateTimer();
            }, 1000);
            
            // Створюємо перші кілька сердець
            for (let i = 0; i < 5; i++) {
                setTimeout(createHeart, i * 200);
            }
        }

        // ================== ГРА 3: Вгадай число ==================
        function initNumberGame() {
            // Якщо гра вже пройдена, не переініціалізовуємо
            if (gameState.completedGames[2]) return;
            
            // Загадане число (від 1 до 100)
            const secretNumber = 77; // Символізує відсоток щастя від кохання
            let guessCount = 0;
            let lastGuess = null;
            
            // Оновлюємо статистику
            document.getElementById('guess-count').textContent = '0';
            document.getElementById('last-guess').textContent = '-';
            document.getElementById('game3-feedback').innerHTML = '';
            document.getElementById('number-input').value = '';
            
            // Обробник кнопки "Перевірити число"
            document.getElementById('guess-btn').onclick = function() {
                const input = document.getElementById('number-input');
                const guess = parseInt(input.value);
                
                if (isNaN(guess) || guess < 1 || guess > 100) {
                    document.getElementById('game3-feedback').innerHTML = '<p style="color: #ffcc00;">Будь ласка, введи число від 1 до 100!</p>';
                    return;
                }
                
                guessCount++;
                lastGuess = guess;
                
                // Оновлюємо статистику
                document.getElementById('guess-count').textContent = guessCount;
                document.getElementById('last-guess').textContent = guess;
                
                // Перевіряємо число
                let feedback = '';
                if (guess === secretNumber) {
                    feedback = `<p style="color: #4cd964;">Вітаю! Ти вгадав/вгадала! Число ${secretNumber} символізує відсоток щастя, яке дарує справжнє кохання!</p>`;
                    gameState.completedGames[2] = true;
                    updateProgress();
                    
                    setTimeout(() => {
                        showScreen('menu');
                    }, 2000);
                } else if (Math.abs(guess - secretNumber) <= 5) {
                    feedback = `<p style="color: #ff9500">Дуже гаряче! Ти близько!</p>`;
                } else if (Math.abs(guess - secretNumber) <= 10) {
                    feedback = `<p style="color: #ffcc00">Гаряче!</p>`;
                } else if (Math.abs(guess - secretNumber) <= 20) {
                    feedback = `<p style="color: #ffcc00">Тепло</p>`;
                } else if (guess < secretNumber) {
                    feedback = `<p style="color: #5ac8fa">Замало! Спробуй більше число.</p>`;
                } else {
                    feedback = `<p style="color: #5ac8fa">Забагато! Спробуй менше число.</p>`;
                }
                
                document.getElementById('game3-feedback').innerHTML = feedback;
                input.value = '';
                input.focus();
            };
            
            // Дозволяємо натискати Enter для перевірки
            document.getElementById('number-input').addEventListener('keypress', function(e) {
                if (e.key === 'Enter') {
                    document.getElementById('guess-btn').click();
                }
            });
        }

        // ================== ГРА 4: Склади слово ==================
        function initWordGame() {
            // Якщо гра вже пройдена, не переініціалізовуємо
            if (gameState.completedGames[3]) return;
            
            const word = "КОХАННЯ";
            const scrambledWord = shuffleArray(word.split('')).join('');
            
            // Очищаємо контейнери
            document.getElementById('word-slots').innerHTML = '';
            document.getElementById('word-scramble').innerHTML = '';
            document.getElementById('game4-feedback').innerHTML = '';
            
            // Створюємо слоти для букв
            for (let i = 0; i < word.length; i++) {
                const slot = document.createElement('div');
                slot.className = 'slot';
                slot.dataset.index = i;
                slot.dataset.expected = word[i];
                document.getElementById('word-slots').appendChild(slot);
            }
            
            // Створюємо перемішані букви
            const letters = [];
            for (let i = 0; i < scrambledWord.length; i++) {
                const letter = document.createElement('div');
                letter.className = 'letter';
                letter.textContent = scrambledWord[i];
                letter.draggable = true;
                letter.dataset.letter = scrambledWord[i];
                
                // Додаємо обробники подій перетягування
                letter.addEventListener('dragstart', dragStart);
                
                document.getElementById('word-scramble').appendChild(letter);
                letters.push(letter);
            }
            
            // Додаємо обробники подій для слотів
            const slots = document.querySelectorAll('.slot');
            slots.forEach(slot => {
                slot.addEventListener('dragover', dragOver);
                slot.addEventListener('drop', drop);
                slot.addEventListener('dragenter', dragEnter);
                slot.addEventListener('dragleave', dragLeave);
            });
            
            // Змінні для логіки гри
            let draggedLetter = null;
            let placedLetters = Array(word.length).fill(null);
            
            function dragStart(e) {
                draggedLetter = this;
                this.classList.add('dragging');
                e.dataTransfer.setData('text/plain', this.dataset.letter);
            }
            
            function dragOver(e) {
                e.preventDefault();
            }
            
            function dragEnter(e) {
                e.preventDefault();
                this.classList.add('hover');
            }
            
            function dragLeave() {
                this.classList.remove('hover');
            }
            
            function drop(e) {
                e.preventDefault();
                this.classList.remove('hover');
                
                // Перевіряємо, чи слот вже зайнятий
                const slotIndex = parseInt(this.dataset.index);
                
                if (placedLetters[slotIndex]) {
                    // Повертаємо стару букву назад
                    const oldLetter = placedLetters[slotIndex];
                    document.getElementById('word-scramble').appendChild(oldLetter);
                }
                
                // Додаємо нову букву в слот
                this.textContent = draggedLetter.textContent;
                this.classList.add('filled');
                placedLetters[slotIndex] = draggedLetter;
                draggedLetter.remove();
                
                // Перевіряємо, чи слово складено правильно
                checkWord();
            }
            
            function checkWord() {
                let currentWord = '';
                const slots = document.querySelectorAll('.slot');
                
                slots.forEach(slot => {
                    currentWord += slot.textContent;
                });
                
                if (currentWord.length === word.length) {
                    if (currentWord === word) {
                        document.getElementById('game4-feedback').innerHTML = 
                            '<p style="color: #4cd964;">Вітаю! Ти правильно склав/склала слово "КОХАННЯ"!</p>';
                        
                        gameState.completedGames[3] = true;
                        updateProgress();
                        
                        setTimeout(() => {
                            showScreen('menu');
                        }, 1500);
                    } else {
                        document.getElementById('game4-feedback').innerHTML = 
                            '<p style="color: #ff3b30;">Слово складено не правильно. Спробуй ще!</p>';
                    }
                }
            }
        }

        // ================== ДОПОМІЖНІ ФУНКЦІЇ ==================
        // Функція для перемішування масиву
        function shuffleArray(array) {
            const newArray = [...array];
            for (let i = newArray.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [newArray[i], newArray[j]] = [newArray[j], newArray[i]];
            }
            return newArray;
        }

        // Ініціалізація при завантаженні сторінки
        document.addEventListener('DOMContentLoaded', function() {
            // Адаптація для iPhone XS
            if (window.innerWidth <= 400) {
                document.body.style.padding = "10px";
            }
        });
    </script>
</body>
</html>
