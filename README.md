# PRODIGY_WD_03
Your HTML file is a complete Tic-Tac-Toe Training & Strategy Suite built using HTML, CSS, and JavaScript. The project is divided into three main parts:

HTML – Creates the structure.
CSS – Designs the interface.
JavaScript – Adds game logic and AI.

Here's how each part was done.

1. HTML Structure

The HTML creates all the visible elements of the webpage.

It contains:

Training Arena (Game Board)
Configuration Panel
Strategy Tips
Statistics Panel

Example:

<div class="game-grid" id="board">
    <div class="game-cell" data-index="0"></div>
    <div class="game-cell" data-index="8"></div>
</div>

This creates the 9 cells of the Tic-Tac-Toe board.

Each cell has

data-index="0"

through

data-index="8"

which tells JavaScript which square the user clicked.

2. CSS Design

The CSS is responsible for the modern glassmorphism appearance.

It defines:

Background colors
Animations
Rounded corners
Fonts
Hover effects
Themes

Example:

.game-cell{
    aspect-ratio:1;
    border-radius:16px;
    cursor:pointer;
}

This makes every square

perfectly square
rounded
clickable
CSS Variables

At the top,

:root{
    --color-accent:#38bdf8;
}

stores colors as variables.

Later,

color:var(--color-accent);

uses the stored color.

This makes changing themes very easy.

Responsive Layout
.workspace-grid{
display:grid;
grid-template-columns:1.1fr 0.9fr;
}

creates two columns.

Then

@media(max-width:900px)

changes them into one column on mobile devices.

3. JavaScript Variables

The game starts by declaring important variables.

let board=["","","","","","","","",""];

The array represents

0 |1 |2
---------
3 |4 |5
---------
6 |7 |8

Initially every position is empty.

Player

const playerMarker="X";

AI

const aiMarker="O";
4. Winning Conditions
const winningConditions=[
[0,1,2],
[3,4,5],
[6,7,8],
[0,3,6],
[1,4,7],
[2,5,8],
[0,4,8],
[2,4,6]
];

These represent every possible winning line.

For example

0 1 2

means

Top Row

X X X

wins.

5. Detecting a Click

Whenever a player clicks,

boardElement.addEventListener("click",...)

runs.

It checks

Is the square empty?
Is the game still running?

If yes,

makeMove()

is called.

6. Making a Move
function makeMove(index,marker)

does two things.

Updates array
board[index]=marker;

Example

Before

["","","","","","","","",""]

After clicking center

["","","","","X","","","",""]
Updates screen
cell.textContent=marker;

The letter X or O appears.

7. Checking Winner

After every move

checkWin()

is called.

It checks every winning combination.

Example

Board

X X X
O O

It compares

[0,1,2]

If all are X,

return true;

Player wins.

8. AI Difficulty Levels

The project contains three AI levels.

Easy AI
getEasyMove()

Collects every empty square.

Example

Empty

1
3
5
8

Chooses one randomly.

Very easy to beat.

Medium AI
getMediumMove()

It first checks

"Can I win?"

If yes

→ take winning move.

Otherwise

"Can player win?"

If yes

→ block player.

Otherwise

→ random move.

This AI is smarter.

Expert AI
getExpertMove()

This uses the famous

Minimax Algorithm

which makes Tic-Tac-Toe unbeatable.

9. Minimax Algorithm

This is the most important part.

function minimax(...)

The AI imagines every possible future game.

Example

Current

X | O | X
---------
O | X |
---------
| | O

The AI asks

"If I play here,

what will happen?"

Then

"If player responds,

what happens?"

It continues until the game ends.

Scores

AI Win

+10

Player Win

-10

Draw

0

Then it chooses the move with the highest score.

Because it evaluates all possibilities, the Expert AI never loses if implemented correctly.

10. Ending the Game

When someone wins,

endGame()

changes

Victory!

or

AI Wins

or

Draw

It also updates statistics.

11. Statistics

The project stores

stats={
wins,
losses,
draws,
moves
}

Every game updates these values.

Displayed as

Wins
AI Losses
Draws
Total Moves
12. Local Storage

Instead of losing scores after refreshing,

the project uses

localStorage

Example

localStorage.setItem(...)

stores data inside the browser.

Later

localStorage.getItem(...)

retrieves it.

So

scores
themes
logs

remain even after closing the browser.

13. Themes

The function

applyTheme()

changes

document.body.className

between

Default
Emerald
Amber

Only the CSS variables change, so the entire website gets a new look instantly.

14. Strategy Tips

The project stores strategy text inside an object.

Example

const strategyPlaybook={
cornerOpen:{...},
forkTrick:{...}
}

When a new option is selected,

loadStrategyTip()

changes the displayed explanation without reloading the page.

15. Reset Button

When Reset is pressed,

board=["","","","","","","","",""];

Every square becomes empty.

The game starts again.

Statistics remain because they are saved separately.


Technologies Used
Technology	Purpose
HTML	Creates the webpage structure
CSS	Styles the interface, animations, and themes
JavaScript	Controls game logic, AI, statistics, and interactivity
Local Storage	Saves scores, logs, and theme preferences in the browser
Minimax Algorithm	Implements an unbeatable Expert AI

Overall, the application combines a responsive HTML layout, modern CSS styling, and JavaScript game logic to create an interactive Tic-Tac-Toe trainer with three AI difficulty levels, persistent statistics, theme switching, and an unbeatable Expert mode powered by the Minimax algorithm.
