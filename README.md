
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SGMI | ESPOCH</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    font-family: Arial, sans-serif;
}

body {
    background: linear-gradient(135deg,#090510,#160B26,#0B0615);
    color: white;
    min-height: 100vh;
}

header {
    padding: 22px;
    text-align: center;
    background: #1B0D2B;
    border-bottom: 2px solid #A855F7;
    box-shadow: 0 0 20px #7E22CE;
}

header h1 {
    color: #D8B4FE;
    text-shadow: 0 0 12px #A855F7;
}

.container {
    display: flex;
    min-height: calc(100vh - 90px);
}

.sidebar {
    width: 240px;
    padding: 25px;
    background: #10091B;
    border-right: 2px solid #A855F7;
}

.sidebar h2 {
    color: #D8B4FE;
    margin-bottom: 25px;
}

button {
    cursor: pointer;
    background: linear-gradient(90deg,#7E22CE,#A855F7,#C084FC);
    color: white;
    border: 1px solid #E9D5FF;
    border-radius: 10px;
    padding: 12px;
    font-weight: bold;
    transition: .3s;
}

button:hover {
    box-shadow: 0 0 18px #A855F7;
    transform: scale(1.02);
}

.sidebar button {
    width: 100%;
    margin-bottom: 12px;
}

main {
    flex: 1;
    padding: 30px;
}

h2, h3 {
    color: #D8B4FE;
    margin-bottom: 18px;
}

.section {
    display: none;
}

.section.active {
    display: block;
}

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(160px,1fr));
    gap: 20px;
    margin: 25px 0;
}

.card {
    background: linear-gradient(145deg,#211333,#160D25);
    border: 1px solid #A855F7;
    padding: 25px;
    border-radius: 15px;
    box-shadow: 0 0 12px #7E22CE;
}

.card h3 {
    font-size: 15px;
}

.card p {
    font-size: 28px;
    font-weight: bold;
}

form {
    background: #1B102A;
    padding: 25px;
    border: 1px solid #A855F7;
    border-radius: 15px;
    max-width: 600px;
}

input, select {
    width: 100%;
    padding: 13px;
    margin: 10px 0 18px;
    background: #10091B;
    color: white;
    border: 1px solid #A855F7;
    border-radius: 8px;
}

label {
    color: #D8B4FE;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 20px;
    background: #1B102A;
}

th, td {
    padding: 13px;
    border: 1px solid #A855F7;
    text-align: center;
}

th {
    background: #7E22CE;
}

.delete {
    background: #BE185D;
}

.edit {
    background: #6D28D9;
}

.login {
    max-width: 400px;
    margin: 100px auto;
    padding: 30px;
    background: #1B102A;
    border: 1px solid #A855F7;
    border-radius: 18px;
    box-shadow: 0 0 25px #7E22CE;
}

.login button {
    width: 100%;
}

footer {
    text-align: center;
    padding: 20px;
    color: #D8B4FE;
}

@media(max-width:700px) {
    .container {
        flex-direction: column;
    }

    .sidebar {
        width: 100%;
    }

    main {
        padding: 18px;
        overflow-x: auto;
    }
}
</style>
</head>

<body>

<header>
    <h1>💜 SGMI | ESPOCH</h1>
    <p>Sistema de Gestión de Mantenimiento Industrial</p>
</header>

<!-- LOGIN -->

<div id="login" class="login">
    <h2>💜 ACCESO AL SISTEMA</h2>
    <p>ESPOCH | Mantenimiento Industrial</p>

    <label>Usuario</label>
    <input id="usuario" placeholder="Ingrese su usuario">

    <label>Contraseña</label>
    <input id="clave" type="password" placeholder="Ingrese su contraseña">

    <button onclick="iniciarSesion()">Ingresar</button>
    <p id="mensaje"></p>
</div>

<!-- APLICACIÓN -->

<div id="app" class="container" style="display:none">

    <aside class="sidebar">
        <h2>💜 SGMI</h2>

        <button onclick="mostrar('dashboard')">📊 Dashboard</button>
        <button onclick="mostrar('registrar')">📝 Registrar</button>
        <button onclick="mostrar('gestionar')">⚙️ Gestionar</button>
        <button onclick="cerrarSesion()">🚪 Cerrar sesión</button>
    </aside>

    <main>

        <h2>Gestión de equipos industriales</h2>
        <p>ESPOCH | Mantenimiento Industrial</p>
        <br>

        <h3>👥 Integrantes del equipo</h3>
        <p>1. Daniel Quevedo</p>
        <p>2. Nombre del segundo integrante</p>
        <p>3. Joshua Rodriguez</p>

        <hr style="margin:25px 0;border-color:#A855F7">

        <!-- DASHBOARD -->

        <section id="dashboard" class="section active">

            <h2>📊 Panel de control</h2>

            <div class="cards">
                <div class="card">
                    <h3>Total de equipos</h3>
                    <p id="total">0</p>
                </div>

                <div class="card">
                    <h3>Operativos</h3>
                    <p id="operativos">0</p>
                </div>

                <div class="card">
                    <h3>Averiados</h3>
                    <p id="averiados">0</p>
                </div>

                <div class="card">
                    <h3>En mantenimiento</h3>
                    <p id="mantenimiento">0</p>
                </div>
            </div>

            <h3>📈 Distribución por estado</h3>
            <div class="card">
                <div id="grafico"></div>
            </div>

            <h3 style="margin-top:25px">⚙️ Equipos industriales</h3>

            <div style="overflow-x:auto">
                <table>
                    <thead>
                        <tr>
                            <th>Código</th>
                            <th>Nombre</th>
                            <th>Estado</th>
                        </tr>
                    </thead>
                    <tbody id="tablaDashboard"></tbody>
                </table>
            </div>

        </section>

        <!-- REGISTRAR -->

        <section id="registrar" class="section">

            <h2>📝 Registrar nuevo equipo</h2>

            <form onsubmit="registrarEquipo(event)">

                <label>Código</label>
                <input id="codigo" required>

                <label>Nombre</label>
                <input id="nombre" required>

                <label>Estado</label>
                <select id="estado">
                    <option>Operativo</option>
                    <option>Averiado</option>
                    <option>En mantenimiento</option>
                </select>

                <button type="submit">Registrar equipo</button>

            </form>

        </section>

        <!-- GESTIONAR -->

        <section id="gestionar" class="section">

            <h2>🔍 Gestionar equipos industriales</h2>

            <input
                id="buscar"
                placeholder="Buscar por código o nombre"
                oninput="actualizarTabla()"
            >

            <div style="overflow-x:auto">
                <table>
                    <thead>
                        <tr>
                            <th>Código</th>
                            <th>Nombre</th>
                            <th>Estado</th>
                            <th>Acciones</th>
                        </tr>
                    </thead>
                    <tbody id="tablaGestion"></tbody>
                </table>
            </div>

            <div id="editarEquipo" style="margin-top:25px"></div>

        </section>

    </main>

</div>

<footer>
    💜 SGMI | ESPOCH - Sistema de Gestión de Mantenimiento Industrial
</footer>

<script>

// AUTENTICACIÓN DE DEMOSTRACIÓN

function iniciarSesion() {
    let usuario = document.getElementById("usuario").value;
    let clave = document.getElementById("clave").value;

    if(usuario === "admin" && clave === "Practica2026") {
        document.getElementById("login").style.display = "none";
        document.getElementById("app").style.display = "flex";
        actualizarDashboard();
    } else {
        document.getElementById("mensaje").textContent =
            "❌ Credenciales incorrectas";
    }
}

function cerrarSesion() {
    document.getElementById("app").style.display = "none";
    document.getElementById("login").style.display = "block";
    document.getElementById("clave").value = "";
}

// ALMACENAMIENTO LOCAL

let equipos = JSON.parse(localStorage.getItem("equiposSGMI")) || [];

function guardarDatos() {
    localStorage.setItem("equiposSGMI",JSON.stringify(equipos));
}

// MENÚ

function mostrar(seccion) {
    document.querySelectorAll(".section").forEach(s => {
        s.classList.remove("active");
    });

    document.getElementById(seccion).classList.add("active");

    if(seccion === "dashboard") actualizarDashboard();
    if(seccion === "gestionar") actualizarTabla();
}

// REGISTRAR

function registrarEquipo(event) {
    event.preventDefault();

    let codigo = document.getElementById("codigo").value.trim();
    let nombre = document.getElementById("nombre").value.trim();
    let estado = document.getElementById("estado").value;

    if(equipos.some(e => e.codigo.toLowerCase() === codigo.toLowerCase())) {
        alert("Este código ya existe.");
        return;
    }

    equipos.push({
        id: Date.now(),
        codigo,
        nombre,
        estado
    });

    guardarDatos();

    alert("✅ Equipo registrado correctamente");

    event.target.reset();
    actualizarDashboard();
}

// DASHBOARD

function actualizarDashboard() {
    let contar = estado => equipos.filter(e => e.estado === estado).length;

    document.getElementById("total").textContent = equipos.length;
    document.getElementById("operativos").textContent = contar("Operativo");
    document.getElementById("averiados").textContent = contar("Averiado");
    document.getElementById("mantenimiento").textContent = contar("En mantenimiento");

    document.getElementById("tablaDashboard").innerHTML =
        equipos.map(e => `
            <tr>
                <td>${escapar(e.codigo)}</td>
                <td>${escapar(e.nombre)}</td>
                <td>${escapar(e.estado)}</td>
            </tr>
        `).join("");

    let estados = ["Operativo","Averiado","En mantenimiento"];
    let colores = ["#A855F7","#EC4899","#06B6D4"];

    document.getElementById("grafico").innerHTML =
        estados.map((estado,i) => {
            let cantidad = contar(estado);
            let porcentaje = equipos.length ?
                cantidad / equipos.length * 100 : 0;

            return `
                <p style="margin:15px 0">${estado}: ${cantidad}</p>
                <div style="background:#10091B;border-radius:10px;height:18px">
                    <div style="
                        width:${porcentaje}%;
                        background:${colores[i]};
                        height:18px;
                        border-radius:10px">
                    </div>
                </div>
            `;
        }).join("");
}

// EVITAR INSERTAR TEXTO COMO HTML

function escapar(valor) {
    return String(valor).replace(/[&<>"']/g, c => ({
        "&":"&amp;",
        "<":"&lt;",
        ">":"&gt;",
        '"':"&quot;",
        "'":"&#39;"
    })[c]);
}

// BUSCAR Y GESTIONAR

function actualizarTabla() {
    let busqueda = document.getElementById("buscar").value.toLowerCase();

    let filtrados = equipos.filter(e =>
        e.codigo.toLowerCase().includes(busqueda) ||
        e.nombre.toLowerCase().includes(busqueda)
    );

    document.getElementById("tablaGestion").innerHTML =
        filtrados.map(e => `
            <tr>
                <td>${escapar(e.codigo)}</td>
                <td>${escapar(e.nombre)}</td>
                <td>${escapar(e.estado)}</td>
                <td>
                    <button class="edit" onclick="editar(${e.id})">Editar</button>
                    <button class="delete" onclick="eliminar(${e.id})">Eliminar</button>
                </td>
            </tr>
        `).join("");
}

// EDITAR

function editar(id) {
    let equipo = equipos.find(e => e.id === id);

    if(!equipo) return;

    document.getElementById("editarEquipo").innerHTML = `
        <h3>✏️ Modificar equipo</h3>

        <form onsubmit="guardarEdicion(event,${id})">
            <label>Código</label>
            <input id="editCodigo" value="${escapar(equipo.codigo)}" required>

            <label>Nombre</label>
            <input id="editNombre" value="${escapar(equipo.nombre)}" required>

            <label>Estado</label>
            <select id="editEstado">
                ${["Operativo","Averiado","En mantenimiento"].map(s =>
                    `<option ${s === equipo.estado ? "selected" : ""}>${s}</option>`
                ).join("")}
            </select>

            <button type="submit">Guardar cambios</button>
        </form>
    `;
}

// GUARDAR EDICIÓN

function guardarEdicion(event,id) {
    event.preventDefault();

    let codigo = document.getElementById("editCodigo").value.trim();
    let nombre = document.getElementById("editNombre").value.trim();

    if(equipos.some(e =>
        e.id !== id && e.codigo.toLowerCase() === codigo.toLowerCase()
    )) {
        alert("Este código ya existe.");
        return;
    }

    let equipo = equipos.find(e => e.id === id);

    if(!equipo) return;

    equipo.codigo = codigo;
    equipo.nombre = nombre;
    equipo.estado = document.getElementById("editEstado").value;

    guardarDatos();
    actualizarTabla();
    actualizarDashboard();

    document.getElementById("editarEquipo").innerHTML = "";

    alert("✅ Equipo modificado correctamente");
}

// ELIMINAR

function eliminar(id) {
    if(confirm("¿Está seguro de eliminar este equipo?")) {
        equipos = equipos.filter(e => e.id !== id);

        guardarDatos();
        actualizarTabla();
        actualizarDashboard();

        document.getElementById("editarEquipo").innerHTML = "";

        alert("🗑️ Equipo eliminado correctamente");
    }
}

</script>

</body>
</html>

