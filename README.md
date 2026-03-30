<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>The Ink Shop</title>

<script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-firestore.js"></script>

<style>
body{
margin:0;
font-family:'Segoe UI',sans-serif;
background:linear-gradient(135deg,#0f1a14,#1a1030);
color:white;
font-size:14px;
}

.screen{display:none;padding:15px;}
.active{display:block;}

h2{font-size:18px;margin:0 0 10px;}

input{
width:100%;
padding:10px;
border-radius:10px;
border:none;
background:#ffffff11;
color:white;
font-size:14px;
}

button{
width:100%;
padding:10px;
margin-top:8px;
border:none;
border-radius:10px;
background:linear-gradient(45deg,#7fffaf,#a855f7);
color:white;
font-size:14px;
}

.box{
background:#ffffff0a;
padding:12px;
margin-top:10px;
border-radius:12px;
}

.nav{
position:fixed;
bottom:0;
width:100%;
background:#000000cc;
display:flex;
justify-content:space-around;
padding:8px 0;
}

.nav button{
background:none;
font-size:18px;
}

.profile{
text-align:center;
}

.profile img{
width:80px;
height:80px;
border-radius:50%;
object-fit:cover;
border:2px solid #7fffaf;
}
</style>
</head>

<body>

<!-- HOME -->
<div id="home" class="screen active">
<h2>💰 <span id="coins">0</span></h2>
<input id="codeInput" placeholder="Código">
<button onclick="redeem()">Canjear</button>
</div>

<!-- SHOP -->
<div id="shop" class="screen">
<h2>🛒 Tienda</h2>
<div class="box">
Fan Art Normal
<button onclick="buy(30,'Normal')">30</button>
</div>
<div class="box">
Fan Art Ultra
<button onclick="buy(57,'Ultra')">57</button>
</div>
</div>

<!-- USER -->
<div id="user" class="screen">

<div class="profile">
<img id="avatar" src="https://via.placeholder.com/80">
<input type="file" onchange="changeAvatar(event)">
</div>

<h2 id="username">Usuario</h2>
<button onclick="changeName()">Cambiar nombre</button>

<ul id="history"></ul>
</div>

<!-- ADMIN -->
<div id="admin" class="screen">
<h2>👑 Admin</h2>

<div id="orders"></div>

<h3>Generar</h3>
<button onclick="gen(2)">2</button>
<button onclick="gen(5)">5</button>
<button onclick="gen(7)">7</button>
<button onclick="gen(9)">9</button>
<button onclick="gen(12)">12</button>
</div>

<!-- NAV -->
<div class="nav">
<button onclick="go('home')">🏠</button>
<button onclick="go('shop')">🛒</button>
<button onclick="go('user')">👤</button>
<button onclick="login()">👑</button>
</div>

<script>

const firebaseConfig = {
  apiKey: "AIzaSyDYfhoNsHUVu75ZfPOHbV2uM8hm31X8wvI",
  authDomain: "the-ink-shop.firebaseapp.com",
  projectId: "the-ink-shop"
};

firebase.initializeApp(firebaseConfig);
const db = firebase.firestore();

let coins=0;
let username="Usuario";
let history=[];
let orders=[];

function go(s){
document.querySelectorAll(".screen").forEach(e=>e.classList.remove("active"));
document.getElementById(s).classList.add("active");
}

function redeem(){
let input=document.getElementById("codeInput").value;

db.collection("codes").where("code","==",input).get()
.then(s=>{
if(s.empty){alert("Inválido");return;}

s.forEach(doc=>{
let data=doc.data();

if(data.used){
alert("Código ya usado");
return;
}

coins+=data.value;

db.collection("codes").doc(doc.id).update({
used:true
});

history.push("Código +"+data.value);
});

update();
});
}

function buy(price,item){
if(coins<price){alert("No tienes monedas");return;}

coins-=price;
history.push("Compra "+item);

db.collection("orders").add({
user:username,
item:item,
status:"pendiente"
});

update();
}

function login(){
let pass=prompt("Clave:");
if(pass==="Hyperfusion") go("admin");
}

function gen(val){
let code="INK"+Math.floor(Math.random()*10000);

db.collection("codes").add({
code:code,
value:val,
used:false
});

alert(code);
}

function listen(){
db.collection("orders").onSnapshot(s=>{
orders=[];
s.forEach(doc=>{
let d=doc.data();
d.id=doc.id;
orders.push(d);
});
renderOrders();
});
}

function renderOrders(){
let div=document.getElementById("orders");
div.innerHTML="";

orders.forEach(o=>{
let d=document.createElement("div");
d.className="box";
d.innerHTML=o.user+" - "+o.item+" ("+o.status+")";

if(o.status==="pendiente"){
let ok=document.createElement("button");
ok.innerText="✔";
ok.onclick=()=>{
db.collection("orders").doc(o.id).update({status:"en proceso"});
};

let no=document.createElement("button");
no.innerText="✖";
no.onclick=()=>{
db.collection("orders").doc(o.id).update({status:"cancelado"});
};

d.appendChild(ok);
d.appendChild(no);
}

div.appendChild(d);
});
}

function changeName(){
let n=prompt("Nombre:");
if(n){username=n;update();}
}

function changeAvatar(e){
let file=e.target.files[0];
let reader=new FileReader();
reader.onload=function(){
document.getElementById("avatar").src=reader.result;
};
reader.readAsDataURL(file);
}

function update(){
document.getElementById("coins").innerText=coins;
document.getElementById("username").innerText=username;

let h=document.getElementById("history");
h.innerHTML="";
history.forEach(i=>{
let li=document.createElement("li");
li.innerText=i;
h.appendChild(li);
});
}

listen();
update();

</script>

</body>
</html>
