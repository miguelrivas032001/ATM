<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:05070C,100:1E90FF&height=200&section=header&text=Cajero%20ATM&fontSize=64&fontColor=ffffff&fontAlignY=38&desc=Simulador%20de%20cajero%20autom%C3%A1tico%20en%20el%20navegador&descAlignY=60&descSize=18" alt="Cajero ATM" width="100%"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2800&pause=900&color=1E90FF&center=true&vCenter=true&width=520&lines=%F0%9F%94%90+Inicia+sesi%C3%B3n;%F0%9F%92%B0+Deposita+fondos;%F0%9F%92%B5+Retira+efectivo;%F0%9F%93%8A+Consulta+tu+saldo" alt="Funciones"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS3"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/sin_instalaci%C3%B3n-22c55e?style=for-the-badge" alt="Sin instalación"/>
</p>

<p align="center">
  <img src="docs/demo.gif" alt="Demo del cajero ATM" width="640"/>
</p>

---

## 👋 ¿Qué es?

Un **simulador de cajero automático** hecho con HTML, CSS y JavaScript puro. Inicias sesión, depositas, retiras y consultas tu saldo, con pantallas de espera y confirmación como en un cajero real. El saldo se guarda en tu navegador (`localStorage`).

## 📸 Capturas

| 🔐 Login | 🏠 Menú principal |
|:-:|:-:|
| ![Login](docs/01-login.jpg) | ![Menú](docs/03-menu.jpg) |
| **💰 Depositar** | **📊 Saldo** |
| ![Depositar](docs/04-deposito.jpg) | ![Saldo](docs/06-saldo.jpg) |
| **💵 Retirar** | **⏳ Contando dinero** |
| ![Retirar](docs/07-retiro.jpg) | ![Contando](docs/08-contando.jpg) |
| **🚫 Sin fondos** | **🤝 Despedida** |
| ![Sin fondos](docs/10-sinfondos.jpg) | ![Gracias](docs/11-gracias.jpg) |

---

## 🚀 Cómo usarlo

No necesitas instalar nada: solo un navegador (Chrome, Edge, Firefox…).

### 1️⃣ Descarga

```bash
git clone https://github.com/miguelrivas032001/ATM.git
```

<sub>Sin Git: botón verde <b>Code → Download ZIP</b> y descomprime.</sub>

### 2️⃣ Abre

Haz doble clic en **`HTML/Login.html`**.

### 3️⃣ Inicia sesión

| Usuario | Contraseña |
|---|---|
| `miguel` | `123456` |

> [!TIP]
> El saldo empieza en **$0**. Primero entra a **Depositar fondos** y después prueba **Retirar efectivo**.

<details>
<summary>🧹 <b>¿Cómo reinicio el saldo?</b></summary>

Abre las herramientas del navegador (`F12`), ve a la pestaña **Consola**, escribe `localStorage.clear()` y recarga la página.

</details>

---

## 🧭 Recorrido

```mermaid
flowchart TD
    L["🔐 Login"] --> M["🏠 Menú principal"]
    M --> V["📊 Ver saldo"]
    M --> D["💰 Depositar"] --> E["✅ Transacción exitosa"]
    M --> R["💵 Retirar"]
    R -->|hay fondos| C["⏳ Contando"] --> T["🤲 Retire su dinero"] --> E
    R -->|sin fondos| F["🚫 Falta de fondos"]
    M --> X["❌ Salir"]
    E --> G["🤝 Gracias"]
    F --> G
    X --> G
    G --> L
```

## 📁 Estructura

| Carpeta | Contenido |
|---|---|
| `HTML/` | Las pantallas del cajero |
| `CSS/` | Los estilos de cada pantalla |
| `js/` | La lógica que usan las pantallas: login, depósito, retiro y saldo |
| `CLASES/` | Modelo orientado a objetos del cajero (`ATM`, `Cuenta`, `Retiro`, `Deposito`…). Las pantallas **todavía no lo usan** |
| `Img/` | Logos e íconos |

> [!IMPORTANT]
> Es un proyecto **educativo**. El login se valida en el navegador y no protege nada: no lo uses con contraseñas ni datos reales.

<details>
<summary>🩺 <b>Después de depositar sale "archivo no encontrado" (Linux / macOS / GitHub Pages)</b></summary>

`js/depositos.js` redirige a `transaccionExitosa.html`, pero el archivo se llama `TransaccionExitosa.html`. En Windows funciona; en sistemas que distinguen mayúsculas, cambia la `t` por `T` en ese archivo.

</details>

---

<p align="center"><b>¿Te gustó? Deja una ⭐</b></p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1E90FF,100:05070C&height=110&section=footer" alt="" width="100%"/>
</p>
