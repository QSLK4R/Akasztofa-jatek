# Akasztófa játék

## A projekt bemutatása

Ez a projekt egy egyszerű, böngészőben játszható akasztófa játék.

A játék célja, hogy a játékos kitalálja a számítógép által véletlenszerűen kiválasztott magyar szót.

## A játék működése

- A játék véletlenszerűen kiválaszt egy szót.
- A játékos betűket választhat a billentyűzeten megjelenő gombokkal.
- Ha a betű szerepel a szóban, megjelenik a megfelelő helyen.
- Ha a betű nem szerepel a szóban, nő a hibás tippek száma.
- A játékosnak összesen 6 hibázási lehetősége van.
- A játék jelzi, ha a játékos nyert vagy vesztett.
- Az Új játék gombbal újra lehet kezdeni a játékot.

## Felhasznált technológiák

- HTML – az oldal felépítése
- CSS – a játék megjelenése
- JavaScript – a játék működése

## A projekt futtatása

1. Le kell tölteni a projekt fájljait.
2. Meg kell nyitni az `index.html` fájlt egy böngészőben.
3. Ezután már lehet is játszani.

## Készítette

GitHub felhasználónév: qslk4r

## Forráskód

<!DOCTYPE html>
<html lang="hu">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Akasztófa játék</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #14213d;
            color: white;
            text-align: center;
            margin: 0;
            padding: 30px;
        }

        .game {
            background-color: #1f355e;
            max-width: 600px;
            margin: 30px auto;
            padding: 25px;
            border-radius: 15px;
        }

        h1 {
            color: #ffd166;
        }

        #drawing {
            font-family: monospace;
            font-size: 20px;
            white-space: pre;
            margin: 20px;
        }

        #word {
            font-size: 30px;
            letter-spacing: 8px;
            margin: 25px;
        }

        #keyboard button,
        #restart {
            background-color: #ffd166;
            color: #14213d;
            border: none;
            padding: 10px 14px;
            margin: 4px;
            border-radius: 6px;
            cursor: pointer;
            font-weight: bold;
        }

        button:hover {
            background-color: #fca311;
        }

        button:disabled {
            background-color: #888;
            cursor: not-allowed;
        }

        #message {
            font-size: 20px;
            margin: 20px;
            font-weight: bold;
        }
    </style>
</head>

<body>
    <div class="game">
        <h1>Akasztófa játék</h1>
        <p>Találd ki a rejtett magyar szót!</p>

        <div id="drawing"></div>
        <div id="word"></div>

        <p>Hibás tippek: <span id="mistakes">0</span> / 6</p>

        <div id="keyboard"></div>
        <div id="message"></div>

        <button id="restart">Új játék</button>
    </div>

    <script>
        // A játékban használható szavak
        const words = [
            "ALMA",
            "KUTYA",
            "ISKOLA",
            "AUTÓ",
            "MACSKA",
            "BARACK",
            "LABDA",
            "NAP",
            "VIRÁG"
        ];

        // Magyar betűk
        const alphabet = "AÁBCDEÉFGHIÍJKLMNOÓÖŐPQRSTUÚÜVXYZ".split("");

        // Az akasztófa rajzának állapotai
        const hangman = [
            " +---+\n |   |\n     |\n     |\n     |\n     |\n=========",
            " +---+\n |   |\n O   |\n     |\n     |\n     |\n=========",
            " +---+\n |   |\n O   |\n |   |\n     |\n     |\n=========",
            " +---+\n |   |\n O   |\n/|   |\n     |\n     |\n=========",
            " +---+\n |   |\n O   |\n/|\\  |\n     |\n     |\n=========",
            " +---+\n |   |\n O   |\n/|\\  |\n/    |\n     |\n=========",
            " +---+\n |   |\n O   |\n/|\\  |\n/ \\  |\n     |\n========="
        ];

        let selectedWord = "";
        let guessedLetters = [];
        let mistakes = 0;
        let gameOver = false;

        // Véletlenszerű szó kiválasztása
        function chooseRandomWord() {
            const randomIndex = Math.floor(Math.random() * words.length);
            selectedWord = words[randomIndex];
        }

        // Betűgombok létrehozása
        function createKeyboard() {
            const keyboard = document.getElementById("keyboard");
            keyboard.innerHTML = "";

            alphabet.forEach(function(letter) {
                const button = document.createElement("button");

                button.textContent = letter;

                button.addEventListener("click", function() {
                    guessLetter(letter, button);
                });

                keyboard.appendChild(button);
            });
        }

        // Betű ellenőrzése
        function guessLetter(letter, button) {
            if (gameOver || guessedLetters.includes(letter)) {
                return;
            }

            guessedLetters.push(letter);
            button.disabled = true;

            if (!selectedWord.includes(letter)) {
                mistakes++;
            }

            updateGame();
        }

        // A játék frissítése
        function updateGame() {
            const wordElement = document.getElementById("word");

            wordElement.textContent = selectedWord
                .split("")
                .map(function(letter) {
                    return guessedLetters.includes(letter) ? letter : "_";
                })
                .join(" ");

            document.getElementById("mistakes").textContent = mistakes;
            document.getElementById("drawing").textContent = hangman[mistakes];

            // Győzelem ellenőrzése
            const won = selectedWord
                .split("")
                .every(function(letter) {
                    return guessedLetters.includes(letter);
                });

            if (won) {
                gameOver = true;
                document.getElementById("message").textContent =
                    "Gratulálok! Nyertél!";
                disableKeyboard();
            }

            // Vereség ellenőrzése
            if (mistakes >= 6) {
                gameOver = true;
                document.getElementById("message").textContent =
                    "Vesztettél! A keresett szó: " + selectedWord;
                disableKeyboard();
            }
        }

        // Betűgombok letiltása
        function disableKeyboard() {
            const buttons = document.querySelectorAll("#keyboard button");

            buttons.forEach(function(button) {
                button.disabled = true;
            });
        }

        // Új játék indítása
        function startGame() {
            guessedLetters = [];
            mistakes = 0;
            gameOver = false;

            document.getElementById("message").textContent = "";

            chooseRandomWord();
            createKeyboard();
            updateGame();
        }

        // Új játék gomb eseménye
        document.getElementById("restart").addEventListener("click", startGame);

        // Első játék indítása
        startGame();
    </script>
</body>
</html>

