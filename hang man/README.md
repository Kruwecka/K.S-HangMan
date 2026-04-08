<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<title>Hangman</title></title>
<style>
body{
   background: #365c3e;
	background: linear-gradient(90deg,rgba(54, 92, 62, 1) 0%, rgba(0, 255, 8, 1) 68%);
    font-family: Arial;
}

#main{
    width:600px;
    margin:auto;
    margin-top:50px;
    border:1px solid gray;
    padding:20px;
    background:white;
}

h1{
    text-align:center;
}

#Hangman{
    width:300px;
    height:300px;
    border:1px solid black;
    margin:auto;
    position:relative;
}

#Hangman img{
    position:absolute;
    top:0;
    left:0;
    width:300px;
    height:300px;
    display:none;
}

#string{
    margin-top:30px;
    text-align:center;
}

.letter-box{
    display:inline-block;
    width:40px;
    height:50px;
    border-bottom:3px solid black;
    margin:5px;
}

#letters{
    margin-top:30px;
    border:1px solid gray;
    padding:10px;
    text-align:center;
}

.char{
    margin:3px;
    padding:8px 12px;
    font-size:16px;
    cursor:pointer;
}
</style>
</head>
<body>

<div id="main">

<h1>Hangman</h1>

<div id="Hangman">

</div>

<div id="string">

</div>

<div id="letters">
    <div id="keys"></div> 
</div>

</div>

<script>

const alfabet = [
  "A","Ą","B","C","Ć","D","E","Ę","F","G","H","I","J","K","L","Ł","M",
  "N","Ń","O","Ó","P","R","S","Ś","T","U","W","Y","Z","Ź","Ż"
];

const keys = document.querySelector("#keys");
const img = document.querySelector("img"); 
let lang = "pl";
let currentLetter = 1; 
const words = [
  ["komputer","javascript","internet","algorytm"]
];

if(lang === "pl"){
   for(let i = 0; i < alfabet.length; i++){
       const newKey = document.createElement("button");
       newKey.textContent = alfabet[i]; 
       newKey.classList.add("char");
	   newKey.addEventListener('click', gameLoop);
	   keys.appendChild(newKey); 
   }
}


let currentWord = words[0][Math.floor(Math.random() * words[0].length)];
console.log("Wylosowane słowo:", currentWord);


function gameLoop(){
	console.log(currentWord);
	if(currentLetter <= 10){
		img.src = "frames/Hangman_" + currentLetter + ".png";
		currentLetter++;
	}else{
		console.log("GameOver");
		currentLetter = 1; 
	}
}

</script>
</body>
</html>