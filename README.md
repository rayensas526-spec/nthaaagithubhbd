# nthaaagithubhbd
happy birthday 
<!DOCTYPE html>
<html>
<head>

<title>Birthday Surprise</title>

<style>

*{
box-sizing:border-box;
}

body{
margin:0;
height:100vh;
overflow:hidden;
font-family:Arial;
text-align:center;
color:white;
}


/* BACKGROUND SLIDE */

.bg{
position:fixed;
width:100%;
height:100%;
z-index:-2;
background-size:cover;
background-position:center;
animation:slide 12s infinite;
}


@keyframes slide{

0%{
background-image:url('bg1.jpg');
}

33%{
background-image:url('bg2.jpg');
}

66%{
background-image:url('bg3.jpg');
}

100%{
background-image:url('bg1.jpg');
}

}



/* ISI */

.box{
padding-top:70px;
}


h1{
font-size:45px;
animation:goyang 1s infinite;
}



#pesan{

display:inline-block;
max-width:650px;

padding:25px;

margin:20px;

background:rgba(255,255,255,0.25);

border-radius:25px;

backdrop-filter:blur(10px);

font-size:20px;

animation:muncul 1s;

}



button{

padding:15px 30px;

border:none;

border-radius:30px;

font-size:18px;

margin:10px;

cursor:pointer;

}



@keyframes goyang{

50%{
transform:rotate(5deg);
}

}


@keyframes muncul{

from{
opacity:0;
transform:scale(.5);
}

to{
opacity:1;
transform:scale(1);
}

}



/* EMOJI JATUH */

.emoji{

position:absolute;

top:-50px;

font-size:35px;

animation:jatuh 5s linear infinite;

}


.e1{left:5%}
.e2{left:20%;animation-delay:1s}
.e3{left:40%;animation-delay:2s}
.e4{left:60%;animation-delay:3s}
.e5{left:80%;animation-delay:1.5s}
.e6{left:90%;animation-delay:2.5s}



@keyframes jatuh{

to{

transform:translateY(110vh) rotate(360deg);

}

}



/* HATI NAIK */

.hati{

position:absolute;

bottom:-50px;

font-size:45px;

animation:naik 6s infinite;

}


.h1{left:20%}

.h2{left:75%;animation-delay:3s}



@keyframes naik{

to{

transform:translateY(-110vh);

opacity:0;

}

}



/* KARTUN JALAN */

.kartun{

position:absolute;

bottom:20px;

font-size:70px;

left:-150px;

animation:jalan 8s linear infinite;

}



@keyframes jalan{

to{

left:110%;

}

}


</style>

</head>


<body>


<div class="bg"></div>


<div class="box">


<h1>🎂 Happy Birthday Sayang 🎉</h1>


<div id="pesan">
Klik tombol dulu yaa 💗
</div>


<br>


<button onclick="buka()">
💌 Klik ini sayang
</button>


<button onclick="surprise()">
🎁 Klik ini aja sayang
</button>


</div>



<!-- ANIMASI -->

<div class="emoji e1">🎉</div>
<div class="emoji e2">✨</div>
<div class="emoji e3">🎈</div>
<div class="emoji e4">⭐</div>
<div class="emoji e5">💖</div>
<div class="emoji e6">🎊</div>


<div class="hati h1">❤️</div>
<div class="hati h2">💗</div>


<div class="kartun">
🐻🎂🎈
</div>



<script>


function buka(){


document.getElementById("pesan").innerHTML=

"💗 Happyy birthdayy sayangg akuuu 🥳<br><br>"+

"Panjangg umurr yahh sayanggg 🤍<br><br>"+

"Udaa enamm belass nihh cieeee udahh ulangg tahunn ajaaa 🎂<br><br>"+

"Jagaa dirii kamuu baikk baikk yaa disanaaa,<br>"+
"kitaaa jauhh soalnyaa 🥺<br><br>"+

"Happyy birthdayy sekalii lagii sayanggg 💕<br><br>"+

"Makee a wishhh all theee besttt ✨<br><br>"+

"Sekalii lagiii longg livee sayanggg 🎉";

}



function surprise(){


document.getElementById("pesan").innerHTML=

"🎁✨ SURPRISEE ✨🎁<br><br>"+

"Semoga hari kamu selalu indah ❤️";


}



</script>


</body>
</html>
