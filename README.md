<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>𝓑𝓪𝓬𝓬𝓪𝓻𝓪𝓽 𝓒𝓪𝓻𝓭 𝓒𝓸𝓾𝓷𝓽𝓲𝓷𝓰</title>
<style>
body {
    background-color: #121212;
    color: #f5f5f5;
    font-family: 'Roboto', sans-serif;
    width: 600px;
    margin: 0 auto;
    padding: 20px;
    box-sizing: border-box;
}
/* Logo */
#logoContainer{text-align:center;margin-bottom:10px;}
#logoContainer h1{font-family:'Courier New', Courier, monospace;font-size:1.8em;margin:0;}

/* Reset Button */
#resetBtn {padding:8px 20px;background-color:#007BFF;color:#fff;border:none;border-radius:5px;cursor:pointer;font-weight:bold;}
#resetBtn:hover{background-color:#0056b3;}

/* Input Boxes */
.input-section {display:flex;justify-content:space-between;margin-top:20px;}
.input-box {background-color:#1e1e1e;padding:15px;border:none;border-radius:10px;cursor:pointer;width:48%;box-shadow:0 4px 8px rgba(0,0,0,0.3);}
.input-box.selected {border:2px solid #007BFF;}
.player-text,.banker-text{font-size:1.3em;margin-bottom:5px;text-align:center;}
.score{font-size:1.8em;text-align:center;margin-bottom:5px;}
.cards-display{min-height:30px;font-size:1em;text-align:center;}

/* Number Buttons */
#numberButtons {display:grid;grid-template-columns:repeat(5,1fr);gap:10px;margin-top:20px;}
#numberButtons button {width:100%;padding:15px 0;background-color:#007BFF;color:#fff;border:none;border-radius:8px;font-size:1.2em;font-weight:bold;cursor:pointer;}
#numberButtons button:hover{background-color:#0056b3;transform:scale(1.05);}

/* Action Buttons */
#actionButtons{display:flex;justify-content:center;gap:10px;margin-top:20px;}
#submitBtn,#deleteBtn{flex:1;padding:12px 20px;border:none;cursor:pointer;font-size:1.1em;border-radius:8px;font-weight:bold;color:#fff;}
#submitBtn{background-color:#28a745;}
#submitBtn:hover{background-color:#218838;}
#deleteBtn{background-color:#dc3545;}
#deleteBtn:hover{background-color:#c82333;}

/* Prediction Result */
#predictionResult{text-align:center;margin-top:20px;font-size:1.5em;}
.prediction-player{color:blue;font-weight:bold;}
.prediction-banker{color:red;font-weight:bold;}

/* History List */
#historyList{margin-top:20px;list-style:none;padding:10px;background-color:#1e1e1e;border-radius:8px;max-height:150px;overflow-y:auto;}
#historyList li{margin-bottom:8px;padding:8px;background-color:#2c2c2c;border-radius:5px;font-size:0.95em;color:#f5f5f5;}

/* Contact */
#contactLink{text-align:center;margin-top:15px;}
#contactLink a{color:#007BFF;text-decoration:none;font-weight:bold;}
#contactLink a:hover{text-decoration:underline;}
</style>
</head>
<body>
<div id="logoContainer"><h1>𝓑𝓪𝓬𝓬𝓪𝓻𝓪𝓽 𝓒𝓪𝓻𝓭 𝓒𝓸𝓾𝓷𝓽𝓲𝓷𝓰</h1></div>

<div style="text-align:center;margin-bottom:10px;">
<button id="resetBtn" onclick="resetAll()">Reset</button>
</div>

<div class="input-section">
<div id="playerInput" class="input-box selected" onclick="selectInput('player')">
    <div class="player-text">Player</div>
    <div class="score" id="playerScore">0</div>
    <div class="cards-display" id="playerCards"></div>
</div>
<div id="bankerInput" class="input-box" onclick="selectInput('banker')">
    <div class="banker-text">Banker</div>
    <div class="score" id="bankerScore">0</div>
    <div class="cards-display" id="bankerCards"></div>
</div>
</div>

<div id="contactLink">
Contact Telegram: <a href="https://t.me/baccarat0987" target="_blank">@baccarat0987</a>
</div>

<div id="numberButtons">
<button type="button" onclick="addCard('A')">A</button>
<button type="button" onclick="addCard('2')">2</button>
<button type="button" onclick="addCard('3')">3</button>
<button type="button" onclick="addCard('4')">4</button>
<button type="button" onclick="addCard('5')">5</button>
<button type="button" onclick="addCard('6')">6</button>
<button type="button" onclick="addCard('7')">7</button>
<button type="button" onclick="addCard('8')">8</button>
<button type="button" onclick="addCard('9')">9</button>
<button type="button" onclick="addCard('0')">0</button>
</div>

<div id="actionButtons">
<button id="deleteBtn" onclick="deleteLastCard()">&#x2190; Delete</button>
<button id="submitBtn" onclick="submitData()">Submit</button>
</div>

<div id="predictionResult"></div>
<ul id="historyList"></ul>

<script>
let selectedInput='player';
let playerCards=[],bankerCards=[];
let savedHistory=[];
let roundNumber=0;
let pendingPrediction=null;

function selectInput(type){
    selectedInput=type;
    document.getElementById('playerInput').classList.toggle('selected',type==='player');
    document.getElementById('bankerInput').classList.toggle('selected',type==='banker');
}

function addCard(card){
    if(selectedInput==='player' && playerCards.length<3){playerCards.push(card);document.getElementById('playerCards').textContent=playerCards.join(' ');document.getElementById('playerScore').textContent=calcScore(playerCards);}
    else if(selectedInput==='banker' && bankerCards.length<3){bankerCards.push(card);document.getElementById('bankerCards').textContent=bankerCards.join(' ');document.getElementById('bankerScore').textContent=calcScore(bankerCards);}
}

function deleteLastCard(){
    if(selectedInput==='player' && playerCards.length>0){playerCards.pop();document.getElementById('playerCards').textContent=playerCards.join(' ');document.getElementById('playerScore').textContent=calcScore(playerCards);}
    else if(selectedInput==='banker' && bankerCards.length>0){bankerCards.pop();document.getElementById('bankerCards').textContent=bankerCards.join(' ');document.getElementById('bankerScore').textContent=calcScore(bankerCards);}
}

function calcScore(cards){let s=0;cards.forEach(c=>{if(c==='A') s+=1; else if(c==='0') s+=0; else s+=parseInt(c);}); return s%10;}

function determineWinner(pScore,bScore){if(pScore>bScore)return'Player'; else if(bScore>pScore) return 'Banker'; else return 'Tie';}

function calculatePrediction(){
    let lastRounds=savedHistory.slice(-4);
    let playerNum=0,playerZero=0,bankerNum=0,bankerZero=0;
    lastRounds.forEach(r=>{
        r.player.forEach(c=>{if(c==='0') playerZero++; else playerNum++;});
        r.banker.forEach(c=>{if(c==='0') bankerZero++; else bankerNum++;});
    });
    return (playerNum+bankerNum > playerZero+bankerZero)?'Banker':'Player';
}

function submitData(){
    if(playerCards.length<2 || bankerCards.length<2){alert("Enter at least 2 cards each");return;}
    let pScore=calcScore(playerCards);
    let bScore=calcScore(bankerCards);
    let winner=determineWinner(pScore,bScore);

    roundNumber++;

    // Evaluate previous prediction
    if(pendingPrediction && pendingPrediction.shown){
        if(winner===pendingPrediction.prediction){
            pendingPrediction=null;
            document.getElementById('predictionResult').textContent='';
        } else {
            pendingPrediction.repeats++;
            if(pendingPrediction.repeats>=3){
                pendingPrediction.prediction=calculatePrediction();
                pendingPrediction.repeats=0;
            }
        }
    }

    // Generate new prediction every 4 rounds including first 4
    if(roundNumber %4 ===0){
        let newPred=calculatePrediction();
        pendingPrediction={prediction:newPred,repeats:0,shown:true};
    }

    // Show prediction if exists
    if(pendingPrediction && pendingPrediction.shown){
        document.getElementById('predictionResult').innerHTML=(pendingPrediction.prediction==='Player')?'<span class="prediction-player">PLAYER</span>':'<span class="prediction-banker">BANKER</span>';
    } else {
        document.getElementById('predictionResult').textContent='';
    }

    // Save history
    savedHistory.push({player:playerCards.slice(),banker:bankerCards.slice(),winner:winner});
    updateHistory();

    // Reset input
    playerCards=[]; bankerCards=[];
    document.getElementById('playerCards').textContent='';
    document.getElementById('bankerCards').textContent='';
    document.getElementById('playerScore').textContent='0';
    document.getElementById('bankerScore').textContent='0';
}

function updateHistory(){
    let hList=document.getElementById('historyList');
    hList.innerHTML='';
    savedHistory.slice().reverse().slice(0,10).forEach((r,i)=>{
        let li=document.createElement('li');
        li.textContent=`Round ${savedHistory.length-i}: Player [${r.player.join(' ')}] - Banker [${r.banker.join(' ')}] => Winner: ${r.winner}`;
        hList.appendChild(li);
    });
}

function resetAll(){
    playerCards=[]; bankerCards=[]; savedHistory=[]; roundNumber=0; pendingPrediction=null;
    document.getElementById('playerCards').textContent='';
    document.getElementById('bankerCards').textContent='';
    document.getElementById('playerScore').textContent='0';
    document.getElementById('bankerScore').textContent='0';
    document.getElementById('predictionResult').textContent='';
    document.getElementById('historyList').innerHTML='';
}
</script>
</body>
</html>
