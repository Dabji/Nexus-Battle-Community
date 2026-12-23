<div align="center">

<img src="docs/media/logo.webp" alt="The Nexus Battles VI" width="420" />

# 💬 Nexus Battles VI — Community

**La voz de los jugadores: comentarios, reseñas, reportes y moderación.**

<img src="https://img.shields.io/badge/NestJS-11-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS 11" />
<img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5.9" />
<img src="https://img.shields.io/badge/PostgreSQL-datos-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL datos" />
<img src="https://img.shields.io/badge/Pruebas-30%20archivos-C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Pruebas 30 archivos" />
<img src="https://img.shields.io/badge/Licencia-MIT-F2C14E?style=for-the-badge" alt="Licencia MIT" />

<img src="docs/media/demo.gif" alt="Comentario en un producto y cola de moderación donde se oculta un mensaje con su motivo" width="800" />

[🎯 Qué hace](#-qué-hace) · [🧱 Arquitectura](#-arquitectura) · [📍 Moderación](#-el-camino-de-un-comentario) · [🔧 Cómo se hizo](#-cómo-se-hizo) · [🚀 Pruébalo](#-pruébalo-en-tu-equipo) · [🇺🇸 English](#-english)

</div>

---

## 🎯 Qué hace

Community guarda lo que los jugadores dicen sobre los productos y da a los moderadores las herramientas para mantener el espacio sano.

|                          |                                                                                         |
| ------------------------ | --------------------------------------------------------------------------------------- |
| 💬 **Comentarios**       | Con hasta cinco imágenes por comentario                                                 |
| ⭐ **Reseñas**           | Calificación de cada producto                                                           |
| 🧵 **Hilos**             | Conversaciones de hasta 500 mensajes                                                    |
| 🚩 **Reportes**          | Seis motivos: spam, ofensivo, acoso, información falsa, inapropiado y derechos de autor |
| 🤖 **Filtro automático** | Marca términos prohibidos y patrones sospechosos                                        |
| 🧑‍⚖️ **Moderación**        | Aprobar, ocultar, eliminar, marcar o editar, con el motivo escrito                      |

<table>
<tr>
<td align="center" width="50%"><img src="docs/media/moderacion.webp" alt="Cola de moderación" /><br /><sub>Cola de moderación</sub></td>
<td align="center" width="50%"><img src="docs/media/tienda.webp" alt="Tienda con productos" /><br /><sub>Los comentarios viven en cada producto</sub></td>
</tr>
</table>

<sub>Las pantallas son de [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web), grabadas con datos de prueba.</sub>

## 🧱 Arquitectura

Clean + Hexagonal: el dominio no conoce NestJS ni la base de datos, y ESLint lo comprueba en cada PR.

```mermaid
flowchart LR
  web["🎮 Web"] -->|"HTTP + token"| entrada
  acc["🔐 Account"] -->|"informe de privacidad"| entrada
  subgraph srv["💬 Community"]
    direction LR
    entrada["Adaptadores<br/>de entrada"] --> casos["Casos de uso"] --> dominio["Dominio<br/>comentario, reporte, moderación"]
    casos --> salida["Adaptadores<br/>de salida"]
  end
  salida --> base[("PostgreSQL")]

```

- El autor sale **del token**, nunca del formulario: nadie puede escribir en nombre de otra persona.
- **Ocultar no es borrar**: el comentario deja de verse, pero quien modera lo conserva para revisar.
- El filtro automático **marca, no castiga**: la decisión es de una persona.
- Cada acción de moderación guarda quién, cuándo y por qué.

## 📍 El camino de un comentario

```mermaid
flowchart LR
  a["Comentario<br/>publicado"] --> f{"¿El filtro<br/>lo marca?"}
  f -->|"no"| v["Visible"]
  f -->|"sí"| c["Cola de<br/>moderación"]
  v -->|"alguien<br/>lo reporta"| c
  c --> d["Una persona<br/>decide"]
  d --> r["Aprobar · ocultar<br/>eliminar · editar"]
```

## 🔧 Cómo se hizo

A cargo de **Team Gama**, en el primer sprint. Su dominio es pequeño a propósito: conversación y moderación, sin saber nada de precios ni de batallas.

**Lo que se complicó**

- **Ocultar no ocultaba.** El comentario cambiaba de estado, pero la lista pública lo seguía devolviendo completo. Las pruebas pasaban; lo descubrimos recorriendo el flujo como lo haría una persona.
- **Cuatro conexiones, cuatro caídas.** El servicio abría cuatro grupos de conexiones a PostgreSQL y ninguno escuchaba errores: reiniciar la base lo apagaba. Se unificaron.
- **¿El mensaje es una entidad propia?** No. Vive dentro de su hilo, porque el límite de 500 mensajes es una regla del hilo completo. El razonamiento está en la documentación.

## 🚀 Pruébalo en tu equipo

Necesitas **Node.js 24**. Por defecto guarda en memoria, así que no hace falta Docker ni base de datos:

```bash
git clone https://github.com/Dabji/Nexus-Battle-Community.git
cd Nexus-Battle-Community
npm ci
npm run build
npm start
```

|                           |                                          |
| ------------------------- | ---------------------------------------- |
| Documentación de la API   | <http://localhost:3004/api/docs>         |
| Estado del servicio       | <http://localhost:3004/api/health/ready> |
| Hilos (vacíos al empezar) | <http://localhost:3004/api/threads>      |

Crea hilos y comentarios desde la documentación interactiva: funciona sin ningún otro servicio.

<details>
<summary><b>🧪 Pruebas</b></summary>

```bash
npm run test:unit
npm run test:integration
npm run test:coverage   # falla por debajo del 80 %
npm run test:db         # PostgreSQL real con Testcontainers; requiere Docker
```

</details>

<details>
<summary><b>📁 Estructura</b></summary>

```text
src/
├── domain/          Comentarios, reseñas y moderación, sin dependencias
├── application/     Casos de uso y puertos
├── adapters/        HTTP y PostgreSQL
└── infrastructure/  Configuración, migraciones, salud y arranque
```

</details>

## 📖 Documentación

- [Guía técnica](docs/guia-tecnica.md): contratos, configuración y detalle de cada historia
- [Arquitectura y decisiones de moderación](docs/architecture.md)
- [🎓 Aprende con este repositorio](LEARN.md) · [Cómo contribuir](CONTRIBUTING.md) · [Seguridad](SECURITY.md) · [Cambios](CHANGELOG.md)

## 🧩 Parte de Nexus Battles VI

|     | Repositorio                                                                | Qué hace                                   | Datos / tecnología |
| --- | -------------------------------------------------------------------------- | ------------------------------------------ | ------------------ |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | La aplicación: todo lo que ve el jugador   | React              |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Registro, sesión, roles y sanciones        | PostgreSQL         |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Héroes, equipamiento, cofres e inventario  | MongoDB            |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Productos, habilidades y su administración | MongoDB            |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Carrito, pedidos y pago simulado           | PostgreSQL         |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Batallas por turnos, chat e IA de combate  | MongoDB            |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Misiones, dificultades y recompensas       | PostgreSQL         |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Torneos de doble eliminación               | PostgreSQL         |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Subastas, pujas y puja automática          | PostgreSQL         |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Créditos, reservas y apuestas              | PostgreSQL         |
| 💬  | **Community** ← estás aquí                                                 | Comentarios, reseñas y moderación          | PostgreSQL         |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | Avisos en la campana y correos             | MongoDB            |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | Asistente propio en Python, sin LLM        | PostgreSQL         |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS con Terraform, ADR y despliegue        | Terraform          |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, historias de usuario y Scrum      | GitHub Projects    |

## 👥 Quiénes lo construyeron

<table>
<tr>
<td align="center" width="140"><a href="https://github.com/Dabji"><img src="https://github.com/Dabji.png?size=120" width="64" alt="Dabji" /><br /><sub><b>Dabji</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/josemora090525"><img src="https://github.com/josemora090525.png?size=120" width="64" alt="josemora090525" /><br /><sub><b>josemora090525</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/guishe2207"><img src="https://github.com/guishe2207.png?size=120" width="64" alt="guishe2207" /><br /><sub><b>guishe2207</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/Santiagovi2006"><img src="https://github.com/Santiagovi2006.png?size=120" width="64" alt="Santiagovi2006" /><br /><sub><b>Santiagovi2006</b></sub></a><br /><sub>Team Gama</sub></td>
</tr>
</table>

<sub>Según el historial de este repositorio. El equipo completo, de 18 personas, está en [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web#-equipo).</sub>

## 📄 Licencia

Código bajo [licencia MIT](LICENSE). Proyecto académico de la Universidad Pontificia Bolivariana (UPB). El arte y la marca que aparecen en las capturas se rigen por el [inventario de recursos de Web](https://github.com/Dabji/Nexus-Battle-Web/blob/main/docs/assets/inventario-activos.md).

---

<div align="center">

## 🇺🇸 English

</div>

**Community** holds what players say about products in Nexus Battles VI, and gives moderators the tools to keep it healthy.

- **The author comes from the token**, so nobody can post as someone else.
- **Hiding is not deleting:** hidden comments leave the public list but stay available for review.
- **The automatic filter flags, people decide.**
- **Audited moderation:** every action records who, when and why.
- **Clean + Hexagonal**, 30 test files and an 80% coverage floor.

**Run it:** `npm ci && npm run build && npm start` with Node.js 24. It stores data in memory by default; API docs at <http://localhost:3004/api/docs>.

<details>
<summary><b>All 15 repositories</b></summary>

|     | Repository                                                                 | What it does                            | Data / tech     |
| --- | -------------------------------------------------------------------------- | --------------------------------------- | --------------- |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | The app: everything the player sees     | React           |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Sign-up, sessions, roles and sanctions  | PostgreSQL      |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Heroes, gear, chests and inventory      | MongoDB         |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Products, skills and their back office  | MongoDB         |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Cart, orders and simulated checkout     | PostgreSQL      |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Turn-based battles, chat and combat AI  | MongoDB         |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Missions, difficulties and rewards      | PostgreSQL      |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Double-elimination tournaments          | PostgreSQL      |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Auctions, bids and auto-bid             | PostgreSQL      |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Credits, holds and stakes               | PostgreSQL      |
| 💬  | **Community** ← you are here                                               | Comments, reviews and moderation        | PostgreSQL      |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | In-app alerts and emails                | MongoDB         |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | In-house Python assistant, no LLM       | PostgreSQL      |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS with Terraform, ADRs and deployment | Terraform       |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, user stories and Scrum         | GitHub Projects |

</details>

Code under the [MIT License](LICENSE). Academic project of the Universidad Pontificia Bolivariana (UPB).
