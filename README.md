A projekt leírása

Az Akasztófa egy egyszerű, magyar nyelvű szójáték, amelyben a játékosnak ki kell találnia az elrejtett szót.

A program véletlenszerűen kiválaszt egy szót, amelyet a játékos betűk segítségével próbál megfejteni.

A játék működése

A játék véletlenszerűen választ egy szót.

A játékos betűket tippelhet.

A helyes betűk megjelennek a szóban.

Hibás tipp esetén nő a hibák száma.

Maximum 6 hibás tipp engedélyezett.

A játék győzelemmel vagy vereséggel ér véget.

Az Új játék gombbal újra lehet kezdeni.

Felhasznált technológiák

HTML

CSS

JavaScript

Futtatás

A játék az index.html fájl megnyitásával vagy GitHub Pages segítségével online is elérhető.

Forráskód

A teljes programkód alább található.

## Teljes forráskód

```html
<!DOCTYPE html>
<html lang="hu">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Akasztófa játék</title>

<style>
body {
    font-family: Arial, sans-serif;
    text-align: center;
    background: #202b3c;
    color: white;
    padding: 30px;
}

.game {
    max-width: 500px;
    margin: auto;
    background: #304158;
    padding: 30px;
    border-radius: 15px;
}

h1 {
    color: #ffd166;
}

#word {
    font-size: 32px;
    letter-spacing: 10px;
    margin: 30px;
}

#keyboard button {
    margin: 4px;
    padding: 12px;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    background: #ffd166;
    font-weight: bold;
}

#keyboard button:disabled {
    background: #777;
    color: white;
    cursor: not-allowed;
}

#message {
    font-size: 20px;
    margin: 20px;
}

#restart {
    padding: 12px 25px;
    background: #06d6a0;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-size: 16px;
}

#drawing {
    font-size: 24px;
    white-space: pre;
    line-height: 1.3;
}
</style>
</head>

<body>

<div class="game">
    <h1>🎮 Akasztófa játék</h1>
    <p>Találd ki a rejtett magyar szót!</p>

    <div id="drawing"></div>
    <div id="word"></div>

    <p>Hibás tippek:
    <span id="mistakes">0</span> / 6</p>

    <div id="keyboard"></div>
    <div id="message"></div>

    <button id="restart" onclick="startGame()">
        Új játék
    </button>
</div>

<script>
const words = [
    "ALMA",
    "KUTYA",
    "ISKOLA",
    "AUTÓ",
    "MACSKA",
    "BARACK",
    "SZÁMÍTÓGÉP",
    "LABDA",
    "NAP",
    "VIRÁG"
];

const alphabet = "AÁBCDEÉFGHIÍJKLMNOÓÖŐPQRSTUÚÜŰVXYZ";

const hangman = [
` 
    
    
    
    
`,
`
  |
  |
  |
  |
__|__
`,
`
  +---+
  |
  |
  |
__|__
`,
`
  +---+
  |   |
  |
  |
__|__
`,
`
  +---+
  |   |
  O   |
  |
__|__
`,
`
  +---+
  |   |
  O   |
 /|\\  |
__|__
`,
`
  +---+
  |   |
  O   |
 /|\\  |
 / \\  |
__|__
`
];

let selectedWord;
let guessedLetters;
let mistakes;
let gameOver;

function startGame() {
    selectedWord = words[
        Math.floor(Math.random() * words.length)
    ];

    guessedLetters = [];
    mistakes = 0;
    gameOver = false;

    document.getElementById("message").textContent = "";

    createKeyboard();
    updateGame();
}

function createKeyboard() {
    const keyboard = document.getElementById("keyboard");
    keyboard.innerHTML = "";

    for (let letter of alphabet) {
        const button = document.createElement("button");

        button.textContent = letter;

        button.onclick = () => guessLetter(letter, button);

        keyboard.appendChild(button);
    }
}

function guessLetter(letter, button) {
    if (gameOver) return;

    button.disabled = true;

    if (selectedWord.includes(letter)) {
        guessedLetters.push(letter);
    } else {
        mistakes++;
    }

    updateGame();
}

function updateGame() {
    document.getElementById("word").textContent =
        selectedWord.split("").map(letter =>
            guessedLetters.includes(letter) ? letter : "_"
        ).join(" ");

    document.getElementById("mistakes").textContent = mistakes;

    document.getElementById("drawing").textContent =
        hangman[mistakes];

    if (selectedWord.split("").every(letter =>
        guessedLetters.includes(letter)
    )) {
        document.getElementById("message").textContent =
            "Gratulálok! Nyertél!";
        gameOver = true;
        disableKeyboard();
    }

    if (mistakes >= 6) {
        document.getElementById("message").textContent =
            "Sajnos vesztettél! A szó: " + selectedWord;
        gameOver = true;
        disableKeyboard();
    }
}

function disableKeyboard() {
    document.querySelectorAll("#keyboard button").forEach(button => {
        button.disabled = true;
    });
}

startGame();
</script>

</body>
</html>
```
