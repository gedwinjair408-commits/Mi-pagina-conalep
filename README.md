<!DOCTYPE html>
<html lang="es">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Plataforma Escolar | CONALEP 027</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial;
}

body{
background:#0f0f0f;
color:white;
transition:.3s;
}

/* NAV */

nav{
display:flex;
justify-content:space-between;
align-items:center;
padding:15px 30px;
background:#1b1b1b;
}

.logo{
font-size:22px;
font-weight:bold;
}

.led{
color:#00ff88;
text-shadow:
0 0 5px #00ff88,
0 0 10px #00ff88,
0 0 20px #00ff88,
0 0 40px #00ff88;
}

/* LOGIN */

.login{
max-width:400px;
margin:100px auto;
background:#1c1c1c;
padding:30px;
border-radius:10px;
text-align:center;
}

input{
width:100%;
padding:10px;
margin-top:10px;
border:none;
border-radius:6px;
}

button{
padding:10px;
margin-top:10px;
border:none;
border-radius:6px;
background:#ff6f4a;
color:white;
cursor:pointer;
}

/* APP */

.app{
display:none;
}

.container{
max-width:900px;
margin:auto;
padding:40px;
}

.card{
background:#1c1c1c;
padding:20px;
border-radius:10px;
margin-top:20px;
}

/* LISTA */

li{
display:flex;
justify-content:space-between;
margin-top:10px;
}

/* HACKER EFFECT */

.hacker{
color:#00ff88;
font-family:monospace;
animation:blink 1s infinite;
}

@keyframes blink{
50%{opacity:0.4}
}

/* LIGHT MODE */

.light{
background:white;
color:black;
}

.light .card{
background:#f2f2f2;
}

</style>

</head>

<body>

<nav>

<div class="logo">

Plataforma Escolar  
<span class="led">CONALEP 027</span>

</div>

<button onclick="modo()">🌙</button>

</nav>

<!-- LOGIN -->

<div class="login" id="login">

<h2 class="hacker">Sistema Escolar</h2>

<input id="user" placeholder="Usuario">

<input id="pass" type="password" placeholder="Contraseña">

<button onclick="login()">Entrar</button>

</div>

<!-- DASHBOARD -->

<div class="app" id="app">

<div class="container">

<h2>Panel de Tareas</h2>

<div class="card">

<h3>Agregar tarea</h3>

<input id="tarea" placeholder="Nombre de la tarea">

<button onclick="agregar()">Agregar</button>

</div>

<div class="card">

<h3>Buscar tarea</h3>

<input id="buscar" placeholder="Buscar..." onkeyup="buscar()">

</div>

<div class="card">

<h3>Lista de tareas</h3>

<ul id="lista"></ul>

</div>

<div class="card">

<h3>Subir archivo</h3>

<input type="file" id="archivo">

<p id="archivoNombre">Ningún archivo seleccionado</p>

</div>

<div class="card">

<h3>Visitas</h3>

<p id="contador"></p>

</div>

<div class="card">

<h3>Alumno</h3>

<p>Edwin Jair Gutiérrez Orozco</p>
<p>CONALEP 027</p>
<p>4° semestre</p>

</div>

</div>

</div>

<script>

/* LOGIN */

function login(){

let u=document.getElementById("user").value
let p=document.getElementById("pass").value

if(u=="admin" && p=="027"){

document.getElementById("login").style.display="none"
document.getElementById("app").style.display="block"

}else{

alert("Usuario: admin | Contraseña: 027")

}

}

/* MODO */

function modo(){
document.body.classList.toggle("light")
}

/* TAREAS */

let lista=document.getElementById("lista")

function agregar(){

let tarea=document.getElementById("tarea").value

let li=document.createElement("li")

li.innerHTML=tarea+" <button onclick='eliminar(this)'>❌</button>"

lista.appendChild(li)

guardar()

}

function eliminar(btn){

btn.parentElement.remove()

guardar()

}

function guardar(){

localStorage.setItem("tareas",lista.innerHTML)

}

function cargar(){

lista.innerHTML=localStorage.getItem("tareas") || ""

}

cargar()

/* BUSCAR */

function buscar(){

let filtro=document.getElementById("buscar").value.toLowerCase()

let li=lista.getElementsByTagName("li")

for(let i=0;i<li.length;i++){

let txt=li[i].textContent

li[i].style.display=txt.toLowerCase().includes(filtro) ? "" : "none"

}

}

/* ARCHIVO */

document.getElementById("archivo").addEventListener("change",function(){

let archivo=this.files[0]

if(archivo){

document.getElementById("archivoNombre").innerText="Archivo seleccionado: "+archivo.name

}

})

/* VISITAS */

let visitas=localStorage.getItem("visitas")

if(visitas==null){
visitas=1
}else{
visitas++
}

localStorage.setItem("visitas",visitas)

document.getElementById("contador").innerText=visitas

</script>

</body>
</html>
