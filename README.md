# date-invitation-
<!DOCTYPE html>
<html lang="ru">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Приглашение ❤️</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;600&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{

height:100vh;
overflow:hidden;

font-family:Inter,sans-serif;

/* Новый нейтральный фон */
background:
radial-gradient(circle at top, #4a4a4a, #111111);

display:flex;
justify-content:center;
align-items:center;

color:white;

}


.card{

width:90%;
max-width:520px;

background:rgba(255,255,255,.08);

backdrop-filter:blur(18px);

border:1px solid rgba(255,255,255,.15);

border-radius:30px;

padding:45px;

text-align:center;

animation:fade .9s;

box-shadow:0 20px 50px rgba(0,0,0,.5);

}


h1{

font-family:"Cormorant Garamond",serif;

font-size:54px;

font-weight:600;

margin-bottom:20px;

line-height:1.1;

}


p{

font-size:20px;

line-height:1.7;

margin-bottom:35px;

color:#efefef;

}


button{

padding:18px 42px;

font-size:17px;

border:none;

border-radius:999px;

cursor:pointer;

background:white;

color:black;

transition:.35s;

font-weight:600;

}


button:hover{

transform:scale(1.05);

}


.hide{

display:none;

}


.fadeOut{

animation:fadeOut .8s forwards;

}


.fadeIn{

animation:fade .8s;

}


@keyframes fade{

from{

opacity:0;

transform:translateY(30px);

}

to{

opacity:1;

transform:translateY(0);

}

}


@keyframes fadeOut{

to{

opacity:0;

transform:translateY(-25px);

}

}


.small{

font-size:18px;

opacity:.9;

}


</style>

</head>


<body>


<div id="page1" class="card">


<h1>
Приглашаю тебя<br>
на свидание ❤️
</h1>


<p>

Давай сделаем ещё одно красивое воспоминание.

</p>


<button onclick="nextPage()">

Я хочу пойти

</button>


</div>



<div id="page2" class="card hide">


<h1>✨</h1>


<p>

Тогда в субботу в <b>19:00</b><br><br>

Я украду тебя на несколько часов ❤️<br><br>

📍 Место встречи:<br>

<b>Здесь укажи адрес</b><br><br>

😊 Дресс-код: улыбка.<br><br>


<span class="small">

Если ты согласна,<br>

напиши мне об этом.

</span>

</p>


<button onclick="telegram()">

До встречи

</button>


</div>



<script>


function nextPage(){

document.getElementById("page1").classList.add("fadeOut");


setTimeout(()=>{


document.getElementById("page1").style.display="none";


document.getElementById("page2").classList.remove("hide");


document.getElementById("page2").classList.add("fadeIn");


},700);


}



function telegram(){

window.location.href="https://t.me/ТВОЙ_НИК";

}


</script>


</body>

</html>