<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Login - Website Rumah Ibadah</title>

<style>

/* LOGIN PAGE */

#loginPage{
position:fixed;
width:100%;
height:100%;
background:linear-gradient(135deg,#667eea,#764ba2);
display:flex;
justify-content:center;
align-items:center;
z-index:100000;
}

.login-box{
background:white;
padding:40px;
border-radius:15px;
text-align:center;
box-shadow:0 10px 30px rgba(0,0,0,0.3);
width:300px;
animation:fadeIn 1s;
}

.login-box h2{
margin-bottom:20px;
}

.login-box input{
width:100%;
padding:10px;
margin:10px 0;
border-radius:8px;
border:1px solid #ccc;
}

.login-box button{
width:100%;
padding:10px;
background:#667eea;
color:white;
border:none;
border-radius:8px;
cursor:pointer;
font-size:16px;
}

.login-box button:hover{
background:#5a67d8;
}

#error{
color:red;
}

@keyframes fadeIn{
from{opacity:0; transform:translateY(-20px);}
to{opacity:1; transform:translateY(0);}
}

/* WEBSITE disembunyikan dulu */
#mainWebsite{
display:none;
}

/* ===== SEMUA CSS WEBSITE ANDA ===== */

#loading{
position:fixed;
width:100%;
height:100%;
background:#000;
display:flex;
justify-content:center;
align-items:center;
z-index:9999;
color:white;
font-size:30px;
flex-direction:column;
}

.loader{
width:60px;
height:60px;
border:6px solid #fff;
border-top:6px solid cyan;
border-radius:50%;
animation:spin 1s linear infinite;
}

@keyframes spin{
100%{transform:rotate(360deg);}
}

.navbar{
position:fixed;
top:0;
width:100%;
padding:15px 30px;
background:rgba(0,0,0,0.3);
backdrop-filter:blur(10px);
color:white;
display:flex;
justify-content:space-between;
z-index:1000;
transition:0.3s;
}

.navbar.scrolled{
background:black;
}

.navbar a{
color:white;
text-decoration:none;
margin:0 10px;
}

.hero{
height:100vh;
position:relative;
overflow:hidden;
}

.hero img{
position:absolute;
width:100%;
height:100%;
object-fit:cover;
opacity:0;
transition:1.5s;
transform:scale(1.2);
}

.hero img.active{
opacity:1;
transform:scale(1);
}

.overlay{
position:absolute;
width:100%;
height:100%;
background:rgba(0,0,0,0.4);
display:flex;
justify-content:center;
align-items:center;
flex-direction:column;
color:white;
z-index:2;
}

.parallax{
background:url("Pura Pitamaha.jpeg") fixed center/cover;
height:300px;
display:flex;
justify-content:center;
align-items:center;
color:white;
font-size:30px;
font-weight:bold;
}

.container{
display:flex;
gap:40px;
padding:60px;
flex-wrap:wrap;
justify-content:center;
background:linear-gradient(to right,#667eea,#764ba2);
}

.hidden{
opacity:0;
transform:translateY(50px);
transition:1s;
}

.show{
opacity:1;
transform:translateY(0);
}

.card{
width:300px;
height:400px;
perspective:1000px;
}

.inner{
width:100%;
height:100%;
transition:0.8s;
transform-style:preserve-3d;
position:relative;
}

.card:hover .inner{
transform:rotateY(180deg);
}

.front,.back{
position:absolute;
width:100%;
height:100%;
backface-visibility:hidden;
border-radius:20px;
overflow:hidden;
box-shadow:0 15px 30px rgba(0,0,0,0.4);
}

.front img{
width:100%;
height:200px;
object-fit:cover;
}

.front{
background:white;
}

.back{
background:black;
color:white;
transform:rotateY(180deg);
display:flex;
justify-content:center;
align-items:center;
text-align:center;
padding:20px;
}

</style>
</head>
<body>

<!-- LOGIN -->
<div id="loginPage">

<div class="login-box">
<h2>Login Website</h2>

<input type="text" id="username" placeholder="Username">
<input type="password" id="password" placeholder="Password">

<button onclick="login()">Login</button>

<p id="error"></p>

</div>
</div>


<!-- WEBSITE -->
<div id="mainWebsite">

<div id="loading">
<div class="loader"></div>
Loading...
</div>

<div class="navbar">
<div>Website Keberagaman</div>
<div>
<a href="#">Home</a>
<a href="#">Tentang</a>
<a href="#">Kontak</a>
</div>
</div>

<div class="hero">

<img src="Masjid Raya Darussalam.jpg" class="active">
<img src="Gereja Kalimantan Evangelis (GKE).jpg">
<img src="Pura Pitamaha.jpeg">

<div class="overlay">
<h1>3 Rumah Ibadah</h1>
<p>Yang Ada Di Kota Palangka Raya</p>
</div>

</div>

<div class="parallax hidden">
Keberagaman dalam Harmoni Beragama
</div>

<div class="container">

<div class="card hidden">
<div class="inner">
<div class="front">
<img src="Masjid Raya Darussalam.jpg">
<h2>Masjid Raya Darussalam</h2>
</div>
<div class="back">
Masjid Raya Darussalam merupakan salah satu masjid terbesar di Kota Palangka Raya dan menjadi pusat kegiatan keagamaan umat Islam.
</div>
</div>
</div>

<div class="card hidden">
<div class="inner">
<div class="front">
<img src="Gereja Kalimantan Evangelis (GKE).jpg">
<h2>Gereja Evangelis</h2>
</div>
<div class="back">
GKE adalah gereja Protestan yang aktif dalam kegiatan ibadah dan pelayanan masyarakat di Palangka Raya.
</div>
</div>
</div>

<div class="card hidden">
<div class="inner">
<div class="front">
<img src="Pura Pitamaha.jpeg">
<h2>Pura Pitamaha</h2>
</div>
<div class="back">
Pura Pitamaha merupakan tempat ibadah umat Hindu di Palangka Raya yang menjadi simbol toleransi antar umat beragama.
</div>
</div>
</div>

</div>

</div>

<script>

/* LOGIN SYSTEM */

const USER="Kelompok6";
const PASS="kelompok";

function login(){

let u=document.getElementById("username").value;
let p=document.getElementById("password").value;

if(u===USER && p===PASS){

document.getElementById("loginPage").style.display="none";
document.getElementById("mainWebsite").style.display="block";

}else{

document.getElementById("error").innerHTML="Username atau Password salah";

}

}

/* LOADING */
window.addEventListener("load",()=>{
document.getElementById("loading").style.display="none";
});

/* SLIDER */
let slides=document.querySelectorAll(".hero img");
let i=0;

setInterval(()=>{
slides.forEach(s=>s.classList.remove("active"));
i=(i+1)%slides.length;
slides[i].classList.add("active");
},4000);

/* SCROLL ANIMATION */
const observer=new IntersectionObserver(entries=>{
entries.forEach(entry=>{
if(entry.isIntersecting){
entry.target.classList.add("show");
}
});
});

document.querySelectorAll(".hidden").forEach(el=>{
observer.observe(el);
});

</script>

</body>
</html># rumah_ibadah_tugaskelompok6
