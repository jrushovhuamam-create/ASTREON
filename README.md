<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>ASTREON | Batalla de los Reinos</title>

<style>

*{
    box-sizing:border-box;
    margin:0;
    padding:0;
}

html{
    scroll-behavior:smooth;
}

body{
    font-family:Arial,Helvetica,sans-serif;
    background:#f4f4f4;
    color:#111;
}

/* =========================
   MENU
========================= */

header{
    position:sticky;
    top:0;
    z-index:100;
    background:#000;
    color:white;
    padding:18px 5%;
    display:flex;
    justify-content:space-between;
    align-items:center;
}

.logo{
    font-size:26px;
    font-weight:bold;
    letter-spacing:5px;
}

nav a{
    color:white;
    text-decoration:none;
    margin-left:18px;
    font-size:13px;
    font-weight:bold;
}

nav a:hover{
    text-decoration:underline;
}

/* =========================
   INICIO
========================= */

.hero{
    min-height:650px;
    background:white;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    padding:60px 20px;
}

.hero small{
    letter-spacing:4px;
    font-weight:bold;
}

.hero h1{
    font-size:clamp(60px,10vw,120px);
    letter-spacing:12px;
    margin:20px 0 10px;
}

.hero h2{
    letter-spacing:5px;
}

.hero p{
    max-width:750px;
    margin:25px auto;
    color:#555;
    font-size:18px;
    line-height:1.6;
}

.btn{
    display:inline-block;
    background:#000;
    color:white;
    border:1px solid #000;
    padding:13px 20px;
    margin:5px;
    border-radius:6px;
    text-decoration:none;
    font-weight:bold;
    cursor:pointer;
}

.btn:hover{
    background:#333;
}

.btn.white{
    background:white;
    color:black;
}

/* =========================
   SECCIONES
========================= */

section{
    max-width:1200px;
    margin:auto;
    padding:70px 5%;
}

.title{
    border-bottom:2px solid #111;
    margin-bottom:30px;
}

.title h2{
    font-size:38px;
    margin-bottom:12px;
}

.grid{
    display:grid;
    grid-template-columns:
    repeat(auto-fit,minmax(220px,1fr));
    gap:18px;
}

.card{
    background:white;
    border:1px solid #ddd;
    border-radius:12px;
    padding:25px;
}

.card h3{
    margin:10px 0;
}

.card p{
    color:#555;
    line-height:1.6;
}

.icon{
    font-size:45px;
}

/* =========================
   FICHAS
========================= */

table{
    width:100%;
    border-collapse:collapse;
    background:white;
}

th{
    background:#000;
    color:white;
    padding:15px;
    text-align:left;
}

td{
    padding:15px;
    border-bottom:1px solid #ddd;
}

/* =========================
   TABLERO 12 X 12
========================= */

.board{
    display:grid;
    grid-template-columns:
    repeat(12,1fr);

    max-width:600px;
    aspect-ratio:1;

    margin:30px auto;

    border:6px solid black;
}

.cell{
    border:1px solid #777;
    display:flex;
    align-items:center;
    justify-content:center;
    font-size:20px;
}

.cell:nth-child(odd){
    background:white;
}

.cell:nth-child(even){
    background:#111;
    color:white;
}

/* =========================
   MOVIMIENTOS
========================= */

.move-box{
    background:#111;
    color:white;
    padding:30px;
    border-radius:12px;
    text-align:center;
}

#movePiece{
    font-size:70px;
    margin:30px;
}

select{
    padding:12px;
    font-size:16px;
}

/* =========================
   PROTOTIPOS
========================= */

.prototype{
    background:#000;
    color:white;
    border-radius:15px;
    padding:30px;
    margin:18px 0;
}

.prototype p{
    color:#ccc;
    margin-top:10px;
}

.prototype-image{
    height:220px;
    border:1px solid white;
    border-radius:10px;
    margin-top:20px;

    display:flex;
    align-items:center;
    justify-content:center;

    font-size:70px;
}

/* =========================
   HACKER
========================= */

#hacker{
    max-width:none;
    background:#050505;
    color:white;
}

.hacker-content{
    max-width:1100px;
    margin:auto;
}

.terminal{
    background:#000;
    border:1px solid #555;
    border-radius:12px;
    padding:25px;
}

.terminal-top{
    display:flex;
    justify-content:space-between;
    color:#aaa;
    border-bottom:1px solid #444;
    padding-bottom:15px;
}

#terminalLog{
    height:200px;
    overflow:hidden;
    color:#aaa;
    font-family:monospace;
    line-height:1.8;
    padding-top:15px;
}

.hacker-button{
    display:block;
    margin:20px auto;
    padding:13px 25px;
    border:0;
    background:white;
    color:black;
    font-weight:bold;
    cursor:pointer;
}

/* =========================
   FUTURO
========================= */

.future{
    background:#000;
    color:white;
    border-radius:15px;
    padding:30px;
}

.future p{
    color:#ccc;
    line-height:1.6;
}

/* =========================
   FOOTER
========================= */

footer{
    background:#000;
    color:white;
    text-align:center;
    padding:50px;
}

footer p{
    color:#aaa;
    margin-top:10px;
}


/* ==========================================
   PANTALLA DEL HACKER
========================================== */

#hackerScreen{

    display:none;

    position:fixed;

    inset:0;

    background:#000;

    color:white;

    z-index:999999;

    font-family:monospace;

    padding:5vh 5vw;

}

.hacker-box{

    width:100%;

    height:90vh;

    background:#050505;

    border:1px solid #777;

    position:relative;

    padding:25px;

    overflow:hidden;

}

.hacker-bar{

    display:flex;

    justify-content:space-between;

    border-bottom:1px solid #444;

    padding-bottom:15px;

    color:#aaa;

}

#hackLog{

    height:55%;

    margin-top:20px;

    overflow:hidden;

    color:#aaa;

    line-height:1.8;

}

.hack-center{

    position:absolute;

    left:0;

    right:0;

    bottom:90px;

    text-align:center;

}

#hackTitle{

    font-size:clamp(45px,9vw,100px);

    letter-spacing:10px;

    margin:10px;

}

#hackMessage{

    color:#aaa;

    font-size:17px;

}

#unknown{

    display:none;

    font-size:clamp(45px,8vw,100px);

    font-weight:bold;

    letter-spacing:15px;

    margin-top:20px;

}

.hacker-box button{

    position:absolute;

    bottom:25px;

    left:50%;

    transform:translateX(-50%);

    padding:12px 30px;

    background:white;

    color:black;

    border:0;

    font-weight:bold;

    cursor:pointer;

}

.hacker-glitch{

    animation:glitch .12s infinite;

    text-shadow:
    4px 0 white,
    -4px 0 #777;

}

@keyframes glitch{

    0%{
        transform:translate(0);
    }

    25%{
        transform:translate(6px,-2px);
    }

    50%{
        transform:translate(-6px,2px);
    }

    75%{
        transform:translate(3px,1px);
    }

    100%{
        transform:translate(0);
    }

}


/* =========================
   MOVIL
========================= */

@media(max-width:800px){

    header{
        flex-direction:column;
        gap:15px;
    }

    nav{
        text-align:center;
    }

    nav a{
        display:inline-block;
        margin:5px;
    }

    .hero h1{
        letter-spacing:6px;
    }

}

</style>
</head>


<body>


<!-- =================================
     MENU
================================= -->

<header>

<div class="logo">
ASTREON
</div>

<nav>

<a href="#juego">JUEGO</a>

<a href="#fichas">FICHAS</a>

<a href="#tablero">TABLERO</a>

<a href="#movimientos">MOVIMIENTOS</a>

<a href="#prototipos">PROTOTIPOS</a>

<a href="#hacker">HACKER</a>

<a href="#futuro">FUTURO</a>

</nav>

</header>


<!-- =================================
     INICIO
================================= -->

<div class="hero">

<div>

<small>
PROYECTO · VERSIÓN BETA · NO FINAL
</small>

<h1>
ASTREON
</h1>

<h2>
BATALLA DE LOS REINOS
</h2>

<p>

Un juego de estrategia inspirado
en el ajedrez, creado para un tablero
físico de 12 × 12 que en el futuro
buscará conectarse con tecnología digital.

</p>

<a class="btn" href="#juego">
CONOCER EL JUEGO
</a>

<a class="btn white" href="#hacker">
ARCHIVO SECRETO
</a>

</div>

</div>


<!-- =================================
     JUEGO
================================= -->

<section id="juego">

<div class="title">

<h2>
01 · EL JUEGO
</h2>

</div>


<div class="grid">


<div class="card">

<div class="icon">
⚔️
</div>

<h3>
Estrategia
</h3>

<p>

Los jugadores deben planificar
sus movimientos para atacar y
defender su reino.

</p>

</div>


<div class="card">

<div class="icon">
🏰
</div>

<h3>
Reinos
</h3>

<p>

Cada jugador posee un territorio,
un ejército y un castillo.

</p>

</div>


<div class="card">

<div class="icon">
♔
</div>

<h3>
El Rey
</h3>

<p>

Para poder entrar al castillo
enemigo se debe derrotar primero
al Rey.

</p>

</div>


<div class="card">

<div class="icon">
⚡
</div>

<h3>
Turnos
</h3>

<p>

Cada turno cambia inmediatamente
después de realizar un movimiento
válido.

</p>

</div>


</div>

</section>


<!-- =================================
     FICHAS
================================= -->

<section id="fichas">

<div class="title">

<h2>
02 · FICHAS
</h2>

</div>


<table>

<tr>

<th>
FICHA
</th>

<th>
CANTIDAD
</th>

<th>
FUNCIÓN
</th>

</tr>


<tr>

<td>
♟ Peón
</td>

<td>
6
</td>

<td>
Unidad básica de avance y defensa.
</td>

</tr>


<tr>

<td>
🛡️ Escudo
</td>

<td>
6
</td>

<td>
Protege a la ficha que está delante
y se mueve como un peón.
</td>

</tr>


<tr>

<td>
♞ Caballo
</td>

<td>
2
</td>

<td>
Se mueve en forma de L.
</td>

</tr>


<tr>

<td>
⛪ Iglesia
</td>

<td>
2
</td>

<td>
Utiliza su movimiento especial
en forma de T.
</td>

</tr>


<tr>

<td>
◉ Franco
</td>

<td>
1
</td>

<td>
Apunta a una ficha enemiga.
Cuando la elimina, ingresa a la batalla
y puede moverse como el alfil.
</td>

</tr>


<tr>

<td>
🧙 Mago
</td>

<td>
2
</td>

<td>
Ataca en un área de 2 × 3.
</td>

</tr>


<tr>

<td>
♕ Reina
</td>

<td>
1
</td>

<td>
Ficha especial de gran importancia.
</td>

</tr>


<tr>

<td>
♔ Rey
</td>

<td>
1
</td>

<td>
Protege el reino. Al ser derrotado
se permite entrar al castillo.
</td>

</tr>


</table>

</section>


<!-- =================================
     TABLERO
================================= -->

<section id="tablero">

<div class="title">

<h2>
03 · TABLERO 12 × 12
</h2>

</div>


<div class="card">

<p>

El tablero de ASTREON tendrá
12 × 12 casillas.

</p>


<div class="board" id="board"></div>


<p>

El proyecto busca que el tablero
físico tenga sensores capaces de
detectar dónde se encuentran las fichas.

</p>

</div>

</section>


<!-- =================================
     MOVIMIENTOS
================================= -->

<section id="movimientos">

<div class="title">

<h2>
04 · MOVIMIENTOS
</h2>

</div>


<div class="card">

<h3>
Demostración de movimientos
</h3>

<br>


<select id="piece">

<option value="♟|Peón: avanza como un peón.">
Peón
</option>

<option value="🛡️|Escudo: protege al que está adelante y se mueve como un peón.">
Escudo
</option>

<option value="♞|Caballo: se mueve en forma de L.">
Caballo
</option>

<option value="⛪|Iglesia: utiliza su movimiento especial en T.">
Iglesia
</option>

<option value="◉|Franco: apunta a una ficha y después ingresa a la batalla.">
Franco
</option>

<option value="🧙|Mago: ataca en un área de 2 × 3.">
Mago
</option>

<option value="♕|Reina: ficha especial de gran movilidad.">
Reina
</option>

<option value="♔|Rey: se mueve una casilla.">
Rey
</option>

</select>


<button class="btn" onclick="playMove()">

▶ VER MOVIMIENTO

</button>


<div class="move-box">

<div id="moveText">
Selecciona una ficha.
</div>

<div id="movePiece">
♟
</div>

</div>

</div>

</section>


<!-- =================================
     PROTOTIPOS
================================= -->

<section id="prototipos">

<div class="title">

<h2>
05 · PROTOTIPOS
</h2>

</div>


<div class="prototype">

<h3>
PROTOTIPO 01 · IDEA INICIAL
</h3>

<p>
Primer concepto de ASTREON.
</p>

<div class="prototype-image">
♟ ♟ ♟
</div>

</div>


<div class="prototype">

<h3>
PROTOTIPO 02 · DISTRIBUCIÓN
</h3>

<p>
Organización de las piezas y los reinos.
</p>

<div class="prototype-image">
🏰 ♔ ♕ 🏰
</div>

</div>


<div class="prototype">

<h3>
PROTOTIPO 03 · TABLERO
</h3>

<p>
Diseño del tablero de 12 × 12.
</p>

<div class="prototype-image">
▦
</div>

</div>


<div class="prototype">

<h3>
PROTOTIPO 04 · SENSORES
</h3>

<p>
Concepto del futuro sistema
para detectar las fichas.
</p>

<div class="prototype-image">
📡
</div>

</div>


<div class="prototype">

<h3>
PROTOTIPO FUTURO · FÍSICO + DIGITAL
</h3>

<p>
El tablero físico podrá conectarse
con una plataforma digital.
</p>

<div class="prototype-image">
💻
</div>

</div>

</section>


<!-- =================================
     HACKER
================================= -->

<section id="hacker">

<div class="hacker-content">

<div class="title">

<h2 style="color:white">
06 · ARCHIVO DESCONOCIDO
</h2>

</div>


<div class="terminal">

<div class="terminal-top">

<span>
ASTREON SYSTEM
</span>

<span>
UNKNOWN
</span>

</div>


<div id="terminalLog">

Esperando conexión...

</div>


<button
class="hacker-button"
onclick="startHacker()">

INICIAR EVENTO DEL HACKER

</button>


</div>

</div>

</section>


<!-- =================================
     FUTURO
================================= -->

<section id="futuro">

<div class="title">

<h2>
07 · FUTURO
</h2>

</div>


<div class="grid">


<div class="card">

<h3>
01 · Tablero físico
</h3>

<p>
Construir un tablero mejor diseñado,
resistente y preciso.
</p>

</div>


<div class="card">

<h3>
02 · Sensores
</h3>

<p>
Detectar automáticamente
las posiciones de las fichas.
</p>

</div>


<div class="card">

<h3>
03 · Sistema digital
</h3>

<p>
Mostrar la partida en una pantalla.
</p>

</div>


<div class="card">

<h3>
04 · Inteligencia artificial
</h3>

<p>
Crear un modo para jugar
contra una computadora.
</p>

</div>


<div class="card">

<h3>
05 · Nuevas fichas
</h3>

<p>
Seguir creando habilidades
y estrategias.
</p>

</div>


<div class="card">

<h3>
06 · Torneos
</h3>

<p>
Crear partidas competitivas
y eventos.
</p>

</div>


</div>


<div class="future">

<h2>
ASTREON SEGUIRÁ EVOLUCIONANDO
</h2>

<br>

<p>

Esta es una versión Beta y todavía
no es el resultado final.

El objetivo es continuar desarrollando
el tablero físico, los sensores,
la plataforma digital y las reglas.

</p>

</div>

</section>


<!-- =================================
     PIE
================================= -->

<footer>

<h2>
ASTREON
</h2>

<p>
BATALLA DE LOS REINOS
</p>

<p>
VERSIÓN BETA · PROYECTO EN DESARROLLO
</p>

</footer>


<!-- =================================
     PANTALLA DEL HACKER
================================= -->

<div id="hackerScreen">

<div class="hacker-box">


<div class="hacker-bar">

<span>
ASTREON SYSTEM
</span>

<span>
● UNKNOWN CONNECTION
</span>

</div>


<div id="hackLog">
</div>


<div class="hack-center">

<h1 id="hackTitle">
CONNECTION
</h1>


<p id="hackMessage">

UNAUTHORIZED CONNECTION DETECTED...

</p>


<div id="unknown">
UNKNOWN
</div>

</div>


<button onclick="closeHacker()">

CONTINUE

</button>


</div>

</div>


<!-- =================================
     JAVASCRIPT
================================= -->

<script>


/* TABLERO 12 x 12 */

const board =
document.getElementById("board");


for(let i=0;i<144;i++){

    const cell =
    document.createElement("div");

    cell.className="cell";

    board.appendChild(cell);

}


/* MOVIMIENTOS */

function playMove(){

    const selected =
    document.getElementById("piece").value;

    const data =
    selected.split("|");

    const icon =
    data[0];

    const text =
    data[1];

    const piece =
    document.getElementById("movePiece");

    const description =
    document.getElementById("moveText");


    piece.textContent=icon;

    description.textContent=text;


    piece.animate(

        [

            {
                transform:
                "translateX(-100px)"
            },

            {
                transform:
                "translateX(100px)"
            },

            {
                transform:
                "translateX(0)"
            }

        ],

        {

            duration:1200,

            easing:
            "ease-in-out"

        }

    );

}


/* =================================
   HACKER
================================= */

const hackerMessages=[

"> CONNECTION DETECTED...",

"> SECURITY SYSTEM FAILED...",

"> UNKNOWN USER DETECTED...",

"> ACCESSING ASTREON SYSTEM...",

"> SCANNING 12x12 BOARD...",

"> READING PIECES...",

"> READING PROTOTYPES...",

"> BETA FILE FOUND...",

"> IDENTITY: UNKNOWN...",

"> MESSAGE INCOMING..."

];


function startHacker(){


    const screen =
    document.getElementById(
        "hackerScreen"
    );


    const log =
    document.getElementById(
        "hackLog"
    );


    const title =
    document.getElementById(
        "hackTitle"
    );


    const message =
    document.getElementById(
        "hackMessage"
    );


    const unknown =
    document.getElementById(
        "unknown"
    );


    screen.style.display="block";


    log.innerHTML="";


    unknown.style.display="none";


    title.classList.remove(
        "hacker-glitch"
    );


    title.textContent="CONNECTION";


    message.textContent=
    "UNAUTHORIZED CONNECTION DETECTED...";


    let i=0;


    const interval=setInterval(()=>{


        if(i<hackerMessages.length){


            log.innerHTML +=
            hackerMessages[i]
            +"<br>";


            log.scrollTop=
            log.scrollHeight;


            i++;


            if(i===3){

                title.textContent=
                "ACCESS";

            }


            if(i===6){

                title.textContent=
                "WARNING";

                title.classList.add(
                    "hacker-glitch"
                );

            }


        }


        else{


            clearInterval(interval);


            title.textContent=
            "HACKED";


            title.classList.add(
                "hacker-glitch"
            );


            message.textContent=
            "THE UNKNOWN HACKER WAS HERE.";


            setTimeout(()=>{


                message.textContent=
                "FINAL MESSAGE:";


                unknown.textContent=
                "UNKNOWN";


                unknown.style.display=
                "block";


            },1200);


        }


    },600);

}


/* CERRAR HACKER */

function closeHacker(){

    document.getElementById(
        "hackerScreen"
    ).style.display="none";

}


/* EL HACKER APARECE AUTOMÁTICAMENTE
   DESPUÉS DE 8 SEGUNDOS */

setTimeout(

    startHacker,

    8000

);


</script>


</body>
</html>
