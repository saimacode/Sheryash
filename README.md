#shreyash.birthday 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Shreyash 🐰🎂</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Poppins,sans-serif;
}

body{
overflow-x:hidden;
background:linear-gradient(135deg,#ffe4f4,#fff7e6,#e9faff);
text-align:center;
}

.bunny{
position:fixed;
font-size:35px;
animation:float 12s linear infinite;
opacity:.25;
}

@keyframes float{
0%{transform:translateY(110vh) rotate(0deg);}
100%{transform:translateY(-120vh) rotate(360deg);}
}

.balloon{
position:fixed;
bottom:-120px;
font-size:45px;
animation:balloon 10s linear infinite;
}

.balloon:nth-child(2){left:15%;animation-delay:2s;}
.balloon:nth-child(3){left:35%;animation-delay:5s;}
.balloon:nth-child(4){left:60%;animation-delay:1s;}
.balloon:nth-child(5){left:85%;animation-delay:3s;}

@keyframes balloon{
0%{transform:translateY(0);}
100%{transform:translateY(-120vh);}
}

.container{
padding:30px;
position:relative;
z-index:10;
}

h1{
font-size:45px;
color:#ff4d8d;
animation:pop 2s infinite;
}

@keyframes pop{
50%{transform:scale(1.05);}
}

.subtitle{
font-size:22px;
margin:10px;
color:#555;
}

.gallery{
display:flex;
flex-wrap:wrap;
justify-content:center;
gap:20px;
margin-top:35px;
}

.gallery img{
width:240px;
height:320px;
object-fit:cover;
border-radius:25px;
border:6px solid white;
box-shadow:0 10px 25px rgba(0,0,0,.2);
transition:.4s;
}

.gallery img:hover{
transform:scale(1.08);
}

.cake{
font-size:90px;
margin-top:20px;
animation:bounce 2s infinite;
}

@keyframes bounce{
50%{transform:translateY(-10px);}
}

.letter{
margin:35px auto;
max-width:650px;
background:white;
padding:30px;
border-radius:25px;
box-shadow:0 10px 25px rgba(0,0,0,.15);
font-size:20px;
line-height:1.8;
color:#444;
}

.love{
font-size:38px;
color:red;
font-weight:bold;
animation:heartbeat 1.2s infinite;
}

@keyframes heartbeat{
50%{transform:scale(1.15);}
}

footer{
margin:40px;
font-size:20px;
color:#ff4d8d;
}
</style>
</head>

<body>

<div class="bunny" style="left:5%;">🐰</div>
<div class="bunny" style="left:20%;animation-delay:3s;">🐇</div>
<div class="bunny" style="left:45%;animation-delay:5s;">🐰</div>
<div class="bunny" style="left:70%;animation-delay:2s;">🐇</div>
<div class="bunny" style="left:90%;animation-delay:7s;">🐰</div>

<div class="balloon">🎈</div>
<div class="balloon">🎈</div>
<div class="balloon">🎈</div>
<div class="balloon">🎈</div>

<div class="container">

<h1>🎂 Happy Birthday Shreyash 🐰</h1>

<p class="subtitle">
Wishing the cutest soul the happiest birthday!
</p>

<div class="cake">🎂</div>

<div class="gallery">
<img src="photo1.jpg">
<img src="photo2.jpg">
<img src="photo3.jpg">
</div>

<div class="letter">
Happy Birthday, Shreyash! 🐰 You make every moment brighter with your smile, kindness, and laughter. I'm so grateful to have you in my life. May this year bring endless happiness, success, and unforgettable memories. Keep shining and always stay the amazing person you are. <br><br>

<div class="love">
❤️ I Love You ❤️
</div>
</div>

<footer>
Made with ❤️, 🐰 and lots of birthday wishes.
</footer>

</div>

</body>
</html>
