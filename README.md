# worldvision_vote_site.html
World VISION 2026 by RV, Zera, Africa TV2, Eurovision YT, Amiazon
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>World Vision 2026 - Vote</title>

<style>
body{
font-family: Arial;
background:#0b0f2a;
color:white;
text-align:center;
}

.country{
background:#1c2255;
margin:8px;
padding:10px;
border-radius:8px;
display:flex;
justify-content:space-between;
max-width:500px;
margin-left:auto;
margin-right:auto;
}

button{
background:#ffcc00;
border:none;
padding:6px 12px;
border-radius:6px;
cursor:pointer;
}
</style>
</head>

<body>

<h1>🌍 World Vision 2026</h1>
<h2>Vote pour ton pays préféré</h2>

<div id="countries"></div>

<h2>Résultats</h2>
<div id="results"></div>

<script>

const countries = [
"France 🇫🇷",
"Espagne 🇪🇸",
"Italie 🇮🇹",
"Royaume-Uni 🇬🇧",
"Allemagne 🇩🇪",
"Maroc 🇲🇦",
"Sénégal 🇸🇳",
"Nigeria 🇳🇬",
"Afrique du Sud 🇿🇦",
"Turquie 🇹🇷",
"Inde 🇮🇳",
"Chine 🇨🇳",
"Corée du Sud 🇰🇷",
"Japon 🇯🇵",
"États-Unis 🇺🇸",
"Canada 🇨🇦",
"Brésil 🇧🇷",
"Mexique 🇲🇽",
"Argentine 🇦🇷",
"Australie 🇦🇺",
"Nouvelle-Zélande 🇳🇿",
"Égypte 🇪🇬",
"Ukraine 🇺🇦"
]

let votes = JSON.parse(localStorage.getItem("votes")) || {}

function vote(country){
if(!votes[country]) votes[country]=0
votes[country]++
localStorage.setItem("votes",JSON.stringify(votes))
showResults()
}

function showCountries(){
const container=document.getElementById("countries")
countries.forEach(c=>{
const div=document.createElement("div")
div.className="country"
div.innerHTML=`${c} <button onclick="vote('${c}')">Voter</button>`
container.appendChild(div)
})
}

function showResults(){
const res=document.getElementById("results")
res.innerHTML=""
for(let c in votes){
res.innerHTML+=c+" : "+votes[c]+" votes<br>"
}
}

showCountries()
showResults()

</script>

</body>
</html>
