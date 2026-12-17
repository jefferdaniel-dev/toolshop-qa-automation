<div align="center">

<img src="docs/readme/portada.svg" alt="Toolshop QA: pruebas de punta a punta de una compra en línea" width="100%">

<p><b>Pruebas de punta a punta de una compra en línea.</b><br>Busca un producto, lo agrega al carrito y lo paga en <a href="https://practicesoftwaretesting.com">Toolshop</a> hasta obtener la factura, como invitado o con usuario registrado. Los escenarios están en Gherkin en español para que los lea negocio, y el código en inglés.</p>

<p>
<img src="https://img.shields.io/badge/Python-7AA2F7?style=flat-square&logo=python&logoColor=1A1B26" alt="Python">
<img src="https://img.shields.io/badge/Playwright-9ECE6A?style=flat-square&logo=playwright&logoColor=1A1B26" alt="Playwright">
<img src="https://img.shields.io/badge/pytest--bdd-9ECE6A?style=flat-square&logo=pytest&logoColor=1A1B26" alt="pytest-bdd">
<img src="https://img.shields.io/badge/Gherkin-9ECE6A?style=flat-square&logo=cucumber&logoColor=1A1B26" alt="Gherkin">
<img src="https://img.shields.io/badge/Claude_Code-BB9AF7?style=flat-square&logo=anthropic&logoColor=1A1B26" alt="Claude Code">
</p>

<a href="#-así-se-ve">🎬 Así se ve</a> · <a href="#-qué-hace">✨ Qué hace</a> · <a href="#️-cómo-funciona">⚙️ Cómo funciona</a> · <a href="#-empezar">🚀 Empezar</a> · <a href="#-pruebas">🧪 Pruebas</a> · <a href="#-retos-con-la-ia">🤖 Retos con la IA</a> · <a href="#-pendientes">✅ Pendientes</a>

</div>

## 🎬 Así se ve

<p align="center"><img src="docs/readme/demo.gif" alt="Recorrido de una compra en Toolshop con los pasos en Gherkin como subtítulos" width="100%"></p>

## ✨ Qué hace

<table>
  <tr>
    <td width="50%">📋 <b>BDD con datos en los Ejemplos</b><br>Producto, tipo de acceso y dirección viven en tablas <code>Ejemplos</code>; agregar un caso es agregar una fila, sin tocar código.</td>
    <td width="50%">🧱 <b>Page Object Model</b><br>Las páginas exponen acciones y consultas; los steps orquestan y verifican. Sin aserciones dentro de las páginas.</td>
  </tr>
  <tr>
    <td>⏱️ <b>Esperas por la API, no por tiempo</b><br>Cada acción que dispara una petición espera la respuesta de su API y verifica el status. Sin <code>sleep</code> ni reintentos como parche.</td>
    <td>🎯 <b>Locators estables</b><br>Test-id (<code>data-test</code>), rol o texto; nada de XPath ni clases de estilo.</td>
  </tr>
  <tr>
    <td>📸 <b>Evidencia por paso</b><br>Cada escenario guarda una captura por pantalla; la carpeta de una compra exitosa lleva el número de factura.</td>
    <td>🔐 <b>Credenciales seguras</b><br>El usuario de prueba sale de variables de entorno; nunca se imprime y la contraseña sale enmascarada en las capturas.</td>
  </tr>
  <tr>
    <td colspan="2">🐞 <b>Hallazgos documentados</b><br>La suite encontró tres comportamientos del sitio que vale la pena reportar (ver <a href="#hallazgos-de-qa-en-toolshop">Pruebas</a>).</td>
  </tr>
</table>

## ⚙️ Cómo funciona

Un solo escenario en Gherkin y una tabla de `Ejemplos`. Cada fila decide cómo compra (columna `acceso`) y hasta dónde llega (columna `etapa`); una combinación nueva es una fila, sin tocar código.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#24283b','primaryTextColor':'#c0caf5','primaryBorderColor':'#7aa2f7','lineColor':'#7dcfff','fontFamily':'Segoe UI, Helvetica, Arial'}}}%%
flowchart LR
    F[Fila de Ejemplos<br>producto, acceso, etapa] --> A{acceso}
    A -->|invitado| B[Buscar y<br>agregar al carrito]
    A -->|login en la home<br>o en el checkout| B
    B --> C[Checkout con<br>dirección y tarjeta]
    C --> E{etapa}
    E -->|checkout| X[Se detiene<br>antes de pagar]
    E -->|confirmacion| Y[Paga y guarda<br>la factura]
    X --> V[(Evidencias<br>una captura por paso)]
    Y --> V
```

### Ejemplo de escenario

```gherkin
@compra
Esquema del escenario: Comprar un producto según el acceso y la etapa
  Dado que el usuario está en la tienda
  Y que el usuario usa el acceso "<acceso>"
  Y que la compra llega hasta la etapa "<etapa>"
  Cuando busca "<producto>"
  Y abre "<producto>" desde los resultados
  Y agrega el producto al carrito
  Y abre el carrito
  Entonces ve en el carrito "<producto>" con cantidad 1 y el mismo precio del detalle
  Cuando continúa la compra
  Y ingresa la dirección "<calle>" "<numero>" con código postal "<codigo_postal>" en "<pais>"
  Entonces la ciudad y el estado se autocompletan según el código postal
  Cuando llena la tarjeta de prueba
  Entonces la compra termina según la etapa

  # acceso:
  #   invitado o vacío = compra sin cuenta, con un comprador sintético al azar
  #   login_home       = inicia sesión desde la home antes de buscar
  #   login_checkout   = inicia sesión en el paso de login del checkout
  # etapa:
  #   checkout     = llena todo y se detiene antes de pagar (el botón de pagar queda habilitado)
  #   confirmacion = paga y obtiene factura
  Ejemplos:
    | producto           | acceso         | etapa        | pais | codigo_postal | numero | calle                |
    | Thor Hammer        | login_checkout | confirmacion | US   | 10118         | 350    | 5th Avenue           |
    | Cordless Drill 12V | login_home     | checkout     | DE   | 11011         | 1      | Platz der Republik   |
    | Thor Hammer        | invitado       | checkout     | CO   | 110321        | 15-88  | Carrera 6            |
    | Combination Pliers |                | confirmacion | NL   | 1071XX        | 1      | Museumstraat         |
```

La columna `acceso` decide cómo compra cada fila:

| Valor | Qué hace |
|---|---|
| `invitado` o vacío | Compra sin cuenta, con un comprador sintético al azar |
| `login_checkout` | Inicia sesión en el paso de login del checkout |
| `login_home` | Inicia sesión desde la home antes de buscar; el checkout ya reconoce la sesión |

La columna `etapa` decide hasta dónde llega:

| Valor | Qué hace |
|---|---|
| `checkout` | Llena dirección y tarjeta, toma la captura `pago` y se detiene antes de pagar, verificando que el botón de pagar esté habilitado |
| `confirmacion` | Paga, ve "Payment was successful", confirma y recibe la factura `INV-…` |

Un valor desconocido en cualquiera de las dos columnas hace fallar la fila con un mensaje claro.

## 🚀 Empezar

Requisitos: Windows, Python 3.15 y Node/npm. La suite usa Playwright 1.65 (Chromium), pytest 9 con pytest-bdd 9 y python-dotenv; npm solo es un lanzador de comandos cortos, sin dependencias. Los comandos de `npm` usan la ruta `.venv\Scripts\python`, propia de Windows.

```
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m playwright install chromium
copy .env.example .env
```

Completa `.env` con `BASE_URL=https://practicesoftwaretesting.com` y un usuario de prueba de Toolshop en `TEST_USER_EMAIL` y `TEST_USER_PASSWORD`. `.env` no se versiona.

Todos estos comandos abren el navegador visible:

| Comando | Qué corre |
|---|---|
| `npm run toolshop:all` | Toda la suite |
| `npm run toolshop:search` | Búsqueda (`@search`) |
| `npm run toolshop:cart` | Carrito (`@cart`) |
| `npm run toolshop:checkout` | Filas con `etapa` checkout (se detienen antes de pagar) |
| `npm run toolshop:confirmacion` | Filas con `etapa` confirmacion (pagan y obtienen factura) |
| `npm run toolshop:invitado` | Filas como invitado (incluye la celda de acceso vacía) |
| `npm run toolshop:login` | Filas con usuario registrado (`login_checkout` y `login_home`) |

Filtros extra de pytest van después de `--`, por ejemplo `npm run toolshop:confirmacion -- -k "Thor"`. Sin navegador visible: `.venv\Scripts\python -m pytest`.

## 📁 Estructura

```
tests/
├─ features/        # Gherkin: home.feature, purchase.feature
├─ steps/           # Steps de pytest-bdd: orquestan y verifican
├─ pages/           # Page Objects: home, resultados, producto, carrito, login, checkout
├─ data/            # Compradores sintéticos y tarjetas de prueba
└─ conftest.py      # URL base, idioma del navegador, evidencias
brain/              # Backlog, decisiones y bitácora del proyecto
.claude/            # Agentes, orquestador y reglas de seguridad (ver <a href="#-retos-con-la-ia">Retos con la IA</a>)
```

## 🧪 Pruebas

### Evidencias

Cada escenario guarda capturas numeradas en el orden del flujo. Una compra exitosa queda así:

```
evidencias/2026-11-19/15-33-43_confirmacion_Thor-Hammer_login_checkout_INV-2026000011/
├─ 01-home.png
├─ 02-busqueda.png
├─ 03-resultados.png
├─ 04-producto.png
├─ 05-carrito.png
├─ 06-login.png          # formulario lleno, contraseña enmascarada
├─ 07-direccion.png
├─ 08-pago.png
├─ 09-pago-exitoso.png
└─ 10-factura.png
```

El nombre de la carpeta es `<hora>_<etapa o tag>_<producto>_<acceso>`; `search` y `cart` no llevan acceso y la home queda como `<hora>_home`.

Si una compra no llega a la factura, la carpeta queda sin el sufijo `INV-…`: se ve a simple vista qué corrida no terminó. `evidencias/` no se versiona.

### Reporte

Cada corrida deja su propio reporte `reports/<YYYY-MM-DD_HH-MM-SS>_<selección>.html` (autocontenido, se abre con doble clic; `<selección>` sale de `-m` y `-k`, o es `all`; no se sobrescriben). Si un escenario falla, la captura de la pantalla en ese momento queda incrustada en el reporte y en `test-results/`. No se guarda trace ni video. Ambas carpetas están fuera de git.

### Hallazgos de QA en Toolshop

1. **El código postal genera ciudades ficticias.** `GET /postcode-lookup` devuelve ciudad y estado inventados pero fijos por código postal (10001 → "Gianniburgh, New Hampshire"), y la creación de la factura rechaza con 422 cualquier otra ciudad, aunque sea la real. La suite escribe la calle real y verifica que el formulario muestre exactamente lo que devolvió la API.
2. **Una dirección del Reino Unido no se puede completar.** Para GB la API devuelve el estado vacío, pero el formulario lo exige y deja deshabilitado "Proceed to checkout".
3. **La precarga del perfil borra la dirección escrita.** Con sesión iniciada, el checkout pide el perfil del usuario y, si la respuesta llega tarde, sobrescribe los campos ya escritos. Con login desde la home el perfil puede pedirse dos veces. La prueba espera a que el perfil termine de cargar antes de escribir.

## 🤖 Retos con la IA

La IA implementa, propone y revisa; yo decido qué se construye, detecto cuándo algo no es lo que pedí y convierto cada error que se puede repetir en una regla. La arquitectura de agentes viene de mi experiencia laboral, y la idea de las banderas `acceso` y `etapa` en los Ejemplos es mía.

El flujo trabaja una tarea a la vez: **HIRUZEN** orquesta, **PICCOLO** implementa con test primero, cuatro validadores revisan en paralelo (**ROCK LEE**, **SHIKAMARU**, **FURY** y **KAKASHI**) y **JUEZ** dictamina antes de reintentar. Un hook bloquea acciones riesgosas y pide aprobación antes de publicar en GitHub.

| Reto | Mi aporte |
|---|---|
| Una tarea cumplía el criterio escrito, pero no era lo que pedí | La detecté al usarla, pedí revertirla y dejé dos reglas nuevas |
| Cuatro validadores en verde y la captura no mostraba la sesión | Revisé la evidencia como la leería otra persona y exigí el ajuste |
| Un push pasó aunque una regla lo prohibía | Exigí una barrera técnica: publicar siempre pide mi aprobación |

**[Leer los 8 retos y cómo los resolví →](docs/retos-con-ia.md)**

## ✅ Pendientes

La meta es un sistema todo en uno: lanzar pruebas desde la web y recibir el resultado explicado de forma amigable.

- [x] Compra completa como invitado y con usuario registrado (login en la home o en el checkout)
- [x] Evidencia por paso, reporte por corrida y hallazgos documentados
- [ ] **Docker:** imagen reproducible para correr igual en local y en CI
- [ ] **GitHub Actions:** la suite corre en cada push y a demanda, con el reporte como artefacto
- [ ] **Supabase:** historial de corridas, autenticación y login
- [ ] **Front en Vercel:** lanzar una prueba con pasos simples y ver el resultado de forma clara
- [ ] **Agente con LangGraph:** con la API gratuita de Grok, lanza la prueba e interpreta el resultado
- [ ] **Evals:** medir a cada agente con casos y resultados esperados
- [ ] **Skills y mejora cíclica:** convertir partes del flujo en skills y volver a correr los evals para mejorarlos

## 📚 Documentación

| Archivo | Qué tiene |
|---|---|
| [docs/retos-con-ia.md](docs/retos-con-ia.md) | Mi rol, el flujo de agentes, las cifras y los 8 retos con mi aporte |
| [CLAUDE.md](CLAUDE.md) | Reglas del proyecto para la IA |
| [brain/](brain/) | Backlog con criterios, decisiones con su porqué y bitácora |
| [.claude/](.claude/) | Agentes, orquestador y hook de seguridad |
