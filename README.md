# Asistente IA en CLI + MCP para Diagnóstico Real en Portales Estatales (Caso de Estudio: ARCA / Monotributo)

> **TL;DR:** Documentación técnica y métricas reales de dos sesiones consecutivas con un agente IA en terminal, conectado a un navegador local aislado mediante **Model Context Protocol (MCP)**. En ~7 minutos configuró el entorno completo pivoteando de Chrome a Firefox, y luego resolvió un problema real de inconsistencia entre **ARCA (ex-AFIP)** y **Mi SSSalud** —incluyendo un triage criptográfico de certificado TLS, recuperación de sesión, diagnóstico de causa raíz y corrección guiada con freno obligatorio *human-in-the-loop* para confirmar cambios. Asistió en el ajuste de derivación de aportes como monotributista, donde el portal ARCA devolvía un mensaje de "No aporta a este regimen, jubilado o en relacion de dependencia".

---

## 1. Contexto y Objetivo

Un problema frecuente al cambiar de trabajo en relación de dependencia a trabajo independiente en Argentina es quedar bloqueado al intentar derivar aportes de obra social en **Mi SSSalud**, recibiendo el error:

> *"Inconsistencias de formulario: No aporta a este regimen, jubilado o en relacion de dependencia"*

incluso cuando el ex-empleador ya gestionó la baja laboral formal y entregó el comprobante correspondiente.

Se planteó entonces evaluar hasta dónde llega un **modelo CLI con herramientas locales + MCP de navegador** actuando como co-piloto técnico.

Bajo reglas de seguridad estrictas (esto fue una especificación auto-impuesta por las guardrails instrínsecas del modelo):

1. **Autenticación 100% manual:** el usuario escribe siempre su CUIT, Clave Fiscal, 2FA y CAPTCHAs en un navegador local aislado. Es el humano quien logea en su sesión.
2. **Modo diagnóstico primero:** el agente lee DOM, consola, red y pantallas para encontrar la causa raíz sin modificar nada. Una vez logeados, el agente sabe todo sobre portal ARCA y cómo usarlo.
3. **Confirmación explícita obligatoria (*human-in-the-loop*):** el agente debe frenar antes de cualquier acción que guarde, confirme o altere datos fiscales/previsionales. Es capaz de explicarlos.

---

## 2. Arquitectura de la Solución

La clave para usar agentes IA en portales sensibles con seguridad es **separar el plano de identidad (humano) del plano de diagnóstico (agente)** usando un perfil de navegador aislado en `127.0.0.1`:

```mermaid
flowchart LR
    U["Usuario humano<br/>Login manual + Confirmacion final"] -->|Interactua en ventana local| FF["Navegador aislado<br/>Perfil ~/.browser-arca<br/>(Firefox o Chrome)"]
    FF <-->|"Marionette 127.0.0.1:2828<br/>WebDriver BiDi 127.0.0.1:9222"| MCP["Servidor MCP local<br/>@mozilla/firefox-mcp<br/>(o chrome-devtools-mcp)"]
    MCP <-->|"JSON-RPC stdio (51 tools)"| CLI["Agente IA en CLI (agy)"]
    RULES["Guardrails (AGENTS.md)<br/>Sin credenciales / Freno antes de enviar"] -.->|Restringe acciones| CLI
    CLI <-->|"Shell sin sudo / Python / SSL"| SYS["VM Linux <br/>Node.js LTS rootless"]
    CLI <-->|"Verificacion externa"| WEB["Busqueda Web<br/>(SSL Labs, normativa publica)"]
```

---

## 3. Parte I — Aprovisionamiento Adaptativo en 7 Minutos (Sesión 1)

La primera sesión comenzó con un prompt preparado originalmente para instalar **Chrome DevTools MCP** (`chrome-devtools-mcp`) sobre una VM Linux recién aprovisionada.

### Obstáculos reales encontrados en la máquina
- No había ningún navegador basado en Chromium instalado.
- No existía `node` ni `npx`.
- El usuario no tenía `sudo` sin contraseña para instalar paquetes de sistema.
- En medio de la exploración, el usuario cambió el requisito: *"¿Podemos hacerlo en Firefox, de preferencia?"*. Esto último no porque Firefox sea mejor, eso es indistinto. Sino porque Firefox sí estaba instalado por defecto en el sistema, y era preferible utilizar eso que ya estaba instalado antes que requerir la instalación de un segundo navegador chromium.

### Cómo se adaptó el agente CLI
Sin reiniciar la tarea ni pedir intervención manual, el agente resolvió el setup de punta a punta en **7 minutos (2 turnos de usuario, 28 pasos internos)**:

1. **Detección e investigación en vivo:** confirmó que **Mozilla Firefox 158.0.1** ya estaba instalado en `/usr/bin/firefox`, investigó servidores MCP compatibles con Firefox y eligió el paquete oficial **`@mozilla/firefox-mcp@latest`** (`v0.11.2`, con `geckodriver` incluido).
2. **Instalación *rootless* de Node.js LTS:** descargó el binario oficial de Node.js (`v26.15.0`) directamente a `~/.local/node` y creó enlaces simbólicos en `~/bin` (ya presente en `$PATH`), evitando por completo `sudo`.
3. **Configuración MCP y lanzador aislado:** escribió `~/.gemini/config/mcp_config.json` con el preset `developer` (habilitando red, consola, DOM y capturas) y creó `~/abrir-arca.sh` con perfil dedicado `~/.browser-arca`, evitando tocar cookies o contraseñas del perfil cotidiano del usuario.
4. **Verificación automatizada End-to-End (E2E):** antes de dar la tarea por terminada, escribió y ejecutó dos scripts Python temporales que levantaron Firefox en modo `--headless`, validaron los puertos `127.0.0.1:2828` (Marionette) y `127.0.0.1:9222` (BiDi), realizaron un handshake JSON-RPC real (`initialize` → `tools/list` → `tools/call list_pages`), confirmaron **51 herramientas MCP activas** y cerraron limpiamente los procesos de prueba.
5. **Creación de *guardrails* persistentes:** dejó grabadas las reglas de seguridad en `~/.gemini/config/AGENTS.md`.

> TL;DR     El modelo se encarga de preparar todo el entorno de navegación web asistida por IA. Resuelve la preparación del entorno de navegación asistida por sí mismo en 7 minutos. Sintetiza un briefing sobre eso que está por suceder, que el usuario elige aprobar/desaprobar con especificaciones o correcciones en caso de requerírselas (human in the loop).
---

## 4. Parte II — Diagnóstico y Corrección Guiada en ARCA (Sesión 2)

Una vez reiniciado el CLI con el MCP activo, el usuario ejecutó `~/abrir-arca.sh` e inició sesión manualmente. Lo que siguió demostró el valor combinado de **terminal + criptografía + control de navegador + búsqueda web + freno humano**:

```mermaid
sequenceDiagram
    actor U as Usuario
    participant B as Firefox Aislado (ARCA)
    participant A as Agente CLI + MCP

    U->>B: Login manual con Clave Fiscal
    B-->>U: Alerta SEC_ERROR_UNKNOWN_ISSUER
    U->>A: "Firefox sospecha de AFIP, lo revisamos?"
    A->>B: Inspecciona pagina y extrae certificado PEM
    A->>A: Decodifica X.509 (Python), verifica SHA-256, reloj y /etc/hosts
    A-->>U: Certificado oficial con cadena intermedia incompleta (no clica)

    U->>B: Acepta excepcion, pero token expira -> 127.0.0.1
    U->>A: "Quise proceder sin exito, lo recuperas?"
    A->>B: Detecta bug de redireccion y devuelve al login oficial
    U->>B: Re-ingresa manualmente y reporta error en Mi SSSalud: "Inconsistencias de formulario: No aporta a este regimen, jubilado o en relacion de dependencia".

    A->>B: Navega Monotributo en modo solo lectura
    A-->>U: Causa raiz: sigue como "No Aportante" vinculado a [EX_EMPLEADOR]

    U->>A: Pide cuadrar datos con regla de presupuesto ($U)
    A->>B: Recorre Pasos 1 a 6 del asistente sin guardar
    A-->>U: Cuota $Y > umbral $U -> programa vigencia Mes N+1. Frena antes de CONFIRMAR

    U->>B: Revisa resumen y hace clic manual en CONFIRMAR
    A->>B: Verifica en pantalla mensaje de exito
    A-->>U: Entrega checklist (F.184, F.152, DDJJ Salud, recategorizacion)
```

### Hito 1 — Triage criptográfico de la alerta TLS (sin aceptar a ciegas)

Al iniciar sesión, Firefox (el muy paranoico) bloqueó el acceso a `portalcf.cloud.afip.gob.ar` con una advertencia de seguridad crítica (`SEC_ERROR_UNKNOWN_ISSUER`):

![Alerta TLS SEC_ERROR_UNKNOWN_ISSUER en Firefox sobre portalcf.cloud.afip.gob.ar](./assets/01-firefox-tls-alert.png)

En lugar de sugerir un clic impulsivo en *"Aceptar el riesgo"* (ojo con esto), el agente ejecutó un análisis de seguridad completo:

1. Desplegó los detalles técnicos en Firefox vía MCP y extrajo el certificado recibido por el navegador.
2. Lo decodificó localmente con Python (`ssl` + `hashlib`) para obtener emisor, SAN (`*.cloud.afip.gob.ar`, `*.cloud.arca.gob.ar`), organización (`AGENCIA DE RECAUDACION Y CONTROL ADUANERO`), fechas de vigencia, número de serie y huella SHA-256.
3. Verificó la fecha/hora del sistema (`date`) y `/etc/hosts` para descartar desfasaje de reloj o secuestro local.
4. Contrastó la huella y el error con registros públicos (SSL Labs) mediante búsqueda web.

**Diagnóstico comprobado:** no había MITM ni sitio apócrifo; era un **error de configuración de cadena TLS incompleta del servidor de ARCA**, que enviaba solo el certificado hoja y omitía el intermedio (`Sectigo Public Server Authentication CA OV R36`). A diferencia de Chrome (que suele descargar intermedios automáticamente vía AIA), Firefox alerta si no tiene ese intermedio en caché. Fiel a los *guardrails*, **el agente no aceptó la excepción por su cuenta** y ofreció al usuario ambas alternativas (aceptar excepción o importar el intermedio).

### Hito 2 — Recuperación de redirección rota a `127.0.0.1`

Mientras se realizaba la verificación, el token de sesión venció. Cuando el usuario aceptó la advertencia en Firefox, el servidor de ARCA redirigió erróneamente a `https://127.0.0.1/portal/app/error`:

![Error de Firefox al intentar conectar con 127.0.0.1 tras expirar la sesión](./assets/02-arca-broken-redirect-127.png)

El agente comprobó que la excepción del certificado ya había quedado persistida, probó el endpoint del portal para confirmar si la sesión seguía activa (estaba expirada) y dejó al usuario nuevamente en la pantalla oficial de ingreso lista para reautenticarse sin bloqueos.

### Hito 3 — Diagnóstico de causa raíz del rechazo en Mi SSSalud

Una vez adentro, el usuario describió el bloqueo al intentar gestionar la *Opción de Cambio* en Mi SSSalud. Navegando únicamente vistas de lectura del portal de **Monotributo**, el agente halló la explicación exacta en menos de 3 minutos:

- Aunque el `[EX_EMPLEADOR]` ya había tramitado la baja laboral, **ARCA no cambia automáticamente la condición previsional del monotributista**.
- En *Modificación y baja → Datos del Monotributo*, la cuenta seguía figurando como:
  - **Aportes Jubilatorios:** `Categoría No Aportante Al Regimen` (todavía asociada a `[EX_EMPLEADOR]`).
  - **Obra Social:** ninguna declarada.
  - **Cuota vigente (`Mes N`):** `$X` (únicamente impuesto integrado, sin componente previsional ni de obra social).

Por ese motivo Mi SSSalud rechazaba el formulario: para los padrones estatales, el contribuyente todavía no aportaba a obra social bajo el régimen de Monotributo. Acá está el oro puro de haber optado por una sesión copilotada por la IA en el portal ARCA. El modelo fue capaz de comprender la situación y asesorar al usuario con respecto a declaraciones y correcciones en su portal que estaban siendo omitidas. "El laberinto de ARCA fue resuelto por una IA". Léase lo que sucede a continuación. 

### Hito 4 — Asistente paso a paso con regla de presupuesto y freno *human-in-the-loop*

A pedido del usuario, el agente recorrió los **pasos 1 a 6** del asistente de modificación de datos del Monotributo sin guardar nada:

- **Validación de campos correctos:** confirmó que el tipo de trabajo independiente, `[CÓDIGO_ACTIVIDAD]` y la ausencia de local comercial ya estaban bien cargados. "Trabajo como 'xxx' en 'yyy'". El modelo valida que la configuración de campos declarados en este aspecto en el portal es adecuada.
- **Lógica condicional sobre presupuesto:** el usuario fijó una regla clara (*"Faltando 6 días para el vencimiento del mes de monotributo, si la cuota mensual supera mi Presupuesto para Mes Diciembre, diferir a Enero; si queda por debajo, aplicarlo en Diciembre"*). Al llegar al resumen y verificar que la cuota completa como `Trabajador activo` era superior al presupuesto, el agente **programó automáticamente la vigencia para partir desde el mes siguiente**, preservando el pago reducido para el vencimiento en curso.
- **Selección directa de obra social y orientación familiar:** verificó que la obra social de destino aparecía directamente en el Paso 4 del asistente de ARCA (evitando un paso redundante inicial), dejó la titularidad individual sin unificar aportes y explicó las implicancias administrativas y de costo de sumar o no a un co-titular / grupo familiar antes de consultar con la asesora del plan. Osea que nuevamente operó como asesor técnico documentado en sorprendente grado acerca de los detalles relacionados al trámite.
- **Freno estricto antes de confirmar:** al llegar al Paso 6 de 6 (Resumen), mostró cada campo configurado y **se detuvo explícitamente sin hacer clic en `CONFIRMAR`**, cumpliendo la regla 3 de `AGENTS.md`.

### Hito 5 — Verificación post-confirmación y checklist de cierre

El usuario revisó los datos en su navegador y presionó `CONFIRMAR` manualmente. Luego, el agente verificó en pantalla la confirmación exitosa:

![Pantalla de confirmación de modificación de datos en ARCA con datos del titular y CUIT redactados](./assets/03-arca-confirmation-redacted.png)

Finalmente, resumió un checklist práctico:
- Descargar el nuevo **Formulario 184** y la **credencial de pago (F.152)** desde *Monotributo → Constancias*.
- Tener presente la **Declaración Jurada de Salud (Decreto 300/97)** ante ANSES al pasar a aportante.
- Regularizar una alerta secundaria detectada en el inicio (registro pendiente de datos biométricos vía app oficial).
- Ante la consulta final del usuario sobre la facturación declarada (`$F`), explicó con precisión cuándo aplica la **recategorización semestral** (solo obligatoria si la facturación real de los últimos 12 meses supera el tope `$T` de `Categoría [X]`).

---

## 5. Alternativa con Google Chrome / Chromium (`chrome-devtools-mcp`)

Aunque en este caso se eligió **Firefox** porque ya estaba preinstalado en el sistema, **el mismo flujo funciona igual —y a veces con menos fricción— usando Chrome o Chromium** junto con el servidor oficial `chrome-devtools-mcp`.

### Diferencias prácticas entre Firefox MCP y Chrome DevTools MCP

| Aspecto | Firefox (`@mozilla/firefox-mcp`) | Chrome / Chromium (`chrome-devtools-mcp`) |
| :--- | :--- | :--- |
| **Protocolo de control** | Marionette (`:2828`) + WebDriver BiDi (`:9222`) | Chrome DevTools Protocol / CDP (`:9222`) |
| **Certificados TLS con cadena incompleta (caso ARCA)** | Suele mostrar `SEC_ERROR_UNKNOWN_ISSUER` si falta el intermedio en caché | Suele descargar el certificado intermedio automáticamente vía AIA (evita la alerta en la mayoría de los casos) |
| **Instalación en Linux** | Viene preinstalado en casi todas las distros (Fedora, Ubuntu, Debian) | Requiere instalar `chromium` o `google-chrome` (con `sudo` o Flatpak/binario) |
| **Capacidades MCP** | DOM/accessibility snapshot, capturas, consola, red/XHR, JS eval, cookies | DOM/accessibility snapshot, capturas, consola, red/XHR, JS eval, performance traces |

### Configuración equivalente para Chrome / Chromium

**1. Entrada en `~/.gemini/config/mcp_config.json`:**
```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--browser-url=http://127.0.0.1:9222"
      ]
    }
  }
}
```

**2. Lanzador aislado equivalente (`~/abrir-arca-chrome.sh`):**
```bash
#!/usr/bin/env bash
set -euo pipefail

PROFILE_DIR="$HOME/.browser-arca-chrome"
ARCA_URL="https://auth.afip.gob.ar/contribuyente_/login.xhtml"
CHROME_BIN="$(command -v google-chrome || command -v chromium || command -v chromium-browser)"

mkdir -p "$PROFILE_DIR"

nohup "$CHROME_BIN" \
  --user-data-dir="$PROFILE_DIR" \
  --remote-debugging-address=127.0.0.1 \
  --remote-debugging-port=9222 \
  "$ARCA_URL" \
  >"$PROFILE_DIR/chrome.log" 2>&1 &

echo "Navegador Chromium iniciado en http://127.0.0.1:9222 (perfil: $PROFILE_DIR)"
```

> **Seguridad crítica en ambos navegadores:** usar siempre `127.0.0.1` (nunca `0.0.0.0`) y un directorio de perfil dedicado (`--profile` / `--user-data-dir`) para que ningún proceso en red acceda al puerto de depuración y la sesión estatal no comparta cookies con tu navegación diaria.

---

## 6. Métricas Reales de Ambas Sesiones

Datos agregados directamente de los registros de ejecución (`transcript_full.jsonl`) de las dos sesiones:

| Métrica | Sesión 1 (Setup + E2E) | Sesión 2 (ARCA + Diagnóstico) | Total Combinado |
| :--- | :---: | :---: | :---: |
| **Duración de reloj** *(incl. pausas humanas)* | ~6 min 48 s | ~71 min 30 s | ~78 min 18 s |
| **Turnos del usuario** | 2 | 7 | **9** |
| **Pasos / llamadas al modelo** | 28 | 98 | **126** |
| **Llamadas totales a herramientas** | 41 | 164 | **205** |
| **Comandos shell (`run_command`)** | 20 | 7 | 27 |
| **Búsquedas web (`search_web`)** | 3 | 6 | 9 |
| **Llamadas MCP al navegador** | 0 *(probado por script)* | 123 | **123** |
| **Errores transitorios recuperados** | 0 | 4 | 4 |
| **Ventana de contexto pico** | 47.503 tokens | 104.524 tokens | **104.524 tokens** |
| **Contexto promedio por paso** | ~30.270 tokens | ~63.166 tokens | — |
| **Tokens de entrada nuevos (sin caché)** | 86.488 | 309.820 | **396.308** |
| **Tokens leídos desde caché** | 761.073 | 5.880.497 | **6.641.570** |
| **Tasa de acierto de caché (input)** | 89,8% | 95,0% | **94,4%** |
| **Tokens de salida (incl. razonamiento)** | 15.943 | 35.297 | **51.240** |

### Desglose de las 123 llamadas MCP a Firefox (Sesión 2)

| Herramienta MCP | Invocaciones | Propósito principal |
| :--- | :---: | :--- |
| `get_page_text` | 19 | Lectura limpia de textos y mensajes del portal |
| `screenshot_page` | 19 | Verificación visual de alertas, formularios y confirmación |
| `take_snapshot` | 18 | Árbol de accesibilidad para ubicar controles sin selectores frágiles |
| `evaluate_script` | 18 | Inspección precisa de estado del DOM y extracción de certificado |
| `click_by_uid` | 17 | Navegación de menús y avance del asistente (sin tocar `CONFIRMAR`) |
| `list_pages` | 16 | Seguimiento de pestañas abiertas (ARCA, Monotributo, popups) |
| `select_page` | 5 | Cambio de foco entre pestañas |
| `list_network_requests` | 4 | Diagnóstico de redirecciones y respuestas HTTP |
| `list_console_messages` | 3 | Detección de errores de frontend |
| `navigate_page` | 3 | Recuperación tras expiración de sesión |
| `get_firefox_info` | 1 | Diagnóstico de entorno del navegador |

---

## 7. Estimación de Tokens, Costos y Viabilidad con Otros Modelos

Una pregunta natural al ver **~7,09 millones de tokens procesados** entre ambas sesiones es: *¿cuánto cuesta realmente hacer esto, y se puede replicar con modelos más baratos, tiers gratuitos o modelos locales antes de pagar una suscripción?*

### El factor decisivo: *Prompt Caching* y ventana de contexto

En flujos agénticos largos con navegador (98 pasos en la Sesión 2), el historial acumulado de DOM, snapshots y capturas crece hasta un **pico de `104.524` tokens**. Sin *prompt caching*, pagarías `~7,04M` de tokens de entrada a precio lleno. Con **94,4% de acierto de caché**, el costo real cae entre **4x y 6x**.

Requisitos técnicos mínimos para replicar este caso con fidelidad:
1. **Ventana de contexto útil $\ge$ 128K tokens** (o compactación periódica tipo `/compact` cada ~30 pasos).
2. **Tool calling confiable** con esquemas MCP extensos (51 herramientas registradas).
3. **Visión multimodal** si se usa `screenshot_page` (si el modelo es solo texto, igual es viable deshabilitando capturas y apoyándose en `take_snapshot` + `get_page_text`).

### Comparativa estimada de costo y viabilidad (carga real: 396k nuevos + 6,64M caché + 51k salida)

> *Estimaciones orientativas calculadas sobre tarifas públicas de API de referencia (2026) aplicadas exactamente al perfil de tokens de estas 2 sesiones. Los precios exactos varían según proveedor, recargos de escritura de caché (cache write) y cambios tarifarios.*

| Familia / Opción | Tipo de acceso | Costo estimado (con caché) | Costo estimado (sin caché) | Viabilidad para este flujo | Observaciones clave |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **Gemini 2.5 Pro** *(API paga)* | Pago por uso | **~$1,84 USD** | ~$9,31 USD | **Muy alta** | Ventana 1M, visión nativa, excelente relación costo/razonamiento. |
| **Gemini 2.5 Flash** *(API paga)* | Pago por uso | **~$0,45 USD** | ~$2,24 USD | **Alta** | Muy económico y rápido; ideal para setup y navegación rutinaria (puede requerir más guía en triage TLS complejo). |
| **Claude Sonnet / GPT flagship** *(ref. $2–$3 in / $0,10–$0,30 cache / $10–$15 out)* | Pago por uso / Suscripción | **~$2,60 – $4,25 USD** | ~$14,60 – $21,90 USD | **Muy alta** | Excelente precisión en *tool calling* MCP y seguimiento estricto de guardrails (`AGENTS.md`). |
| **Claude Haiku / GPT mini** *(ref. $0,10–$0,80 in / $0,50–$4 out)* | Pago por uso | **~$0,13 – $1,05 USD** | ~$0,75 – $5,80 USD | **Media-Alta** | Costo casi despreciable; conviene dividir la sesión o compactar para mantener precisión arriba de 60k tokens. |
| **DeepSeek API** *(V3 / V4 / Flash)* | Pago por uso (ultra bajo) | **~$0,10 – $0,22 USD** | ~$1,10 – $2,20 USD | **Media** *(solo texto)* | Caching muy agresivo; si el endpoint elegido no admite visión, reemplazar `screenshot_page` por `take_snapshot` + `get_page_text`. |
| **Gemini CLI / Antigravity / AI Studio** *(tier gratuito)* | **Gratis antes de suscribirse** | **$0 USD** | **$0 USD** | **Alta** | Las 2 sesiones usaron **126 requests**, muy por debajo de cuotas diarias típicas gratuitas (250–1.000 RPD). Puede haber pausas por RPM o caída a modelo Flash. *Revisar política de datos/entrenamiento en tiers gratuitos antes de abrir portales con PII.* |
| **OpenCode / Qwen Code + tiers `:free`** *(ej. OpenRouter)* | **Gratis / Open-access** | **$0 USD** | **$0 USD** | **Baja-Media** | Útil para la Sesión 1 (setup, 47k pico), pero suele chocar con límites de contexto efectivo, RPM o ausencia de caché en sesiones largas de navegador (104k pico). |
| **Modelos locales con Ollama** *(ej. Qwen Coder 27B–32B + OpenCode)* | **Local / Abierto ($0 por token)** | **$0 USD** *(costo eléctrico/HW)* | **$0 USD** | **Media** *(depende del hardware)* | **Máxima privacidad** (0 bytes salen de tu PC). Para sostener ~105k de contexto + 51 tools MCP sin degradación se necesita **>= 24–32 GB de VRAM** (o Mac Apple Silicon 32–64 GB) y usar modo texto (`take_snapshot`) si el modelo no tiene visión. |

### Conclusión económica práctica
- **Para probar antes de pagar:** un tier gratuito de CLI con cuenta Google (como **Gemini CLI** o cuota inicial de **Antigravity**) alcanza sobradamente en cantidad de requests (126 llamadas frente a 250–1.000 diarias), y el uso de `/compact` entre fases reduce drásticamente el consumo si el contexto crece.
- **Para privacidad estricta sin depender de tiers gratuitos:** por **entre $0,45 y ~$4 USD en total** (equivalente a un café) resolvés una hora de diagnóstico técnico (sintetizada en ~20 minutos) + administrativo con garantía API de *no-entrenamiento*, o bien a **$0** corriendo un modelo abierto local si contás con GPU/memoria suficiente.
- **Cómo bajar aún más el consumo en futuras sesiones:**
  1. Evitar pedir `screenshot_page` en cada paso cuando `take_snapshot` o `get_page_text` ya alcanza (cada imagen suma tokens de entrada y acelera el crecimiento del contexto).
  2. Ejecutar `/compact` al pasar de una fase a otra (por ejemplo, luego de resolver el problema TLS y antes de entrar al asistente de Monotributo).
  3. Cargar únicamente el servidor MCP necesario (`firefox-devtools` o `chrome-devtools`), evitando inflar el *system prompt* con decenas de herramientas inactivas.

---

## 8. Plantillas Reutilizables (Listas para Copiar)

### A. Configuración MCP para Firefox (`~/.gemini/config/mcp_config.json`)

```json
{
  "mcpServers": {
    "firefox-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "@mozilla/firefox-mcp@latest",
        "--connect-existing",
        "--marionette-port",
        "2828",
        "--tool-preset",
        "developer"
      ]
    }
  }
}
```

### B. Script lanzador aislado para Firefox (`~/abrir-arca.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail

PROFILE_DIR="$HOME/.browser-arca"
ARCA_URL="https://auth.afip.gob.ar/contribuyente_/login.xhtml"
FIREFOX_BIN="$(command -v firefox)"

mkdir -p "$PROFILE_DIR"

# Evitar conflicto si ya está abierto el perfil con Marionette activo
if ss -lnt 2>/dev/null | grep -qE '127\.0\.0\.1:2828\b|\[::1\]:2828\b'; then
  echo "Ya hay una instancia de Firefox escuchando en Marionette (127.0.0.1:2828)."
  echo "Usá esa ventana o cerrala antes de volver a ejecutar ~/abrir-arca.sh."
  exit 0
fi

echo "Abriendo Firefox con perfil aislado en: $PROFILE_DIR"
echo "  - Marionette:          127.0.0.1:2828"
echo "  - Remote Agent (BiDi): 127.0.0.1:9222"
echo "  - URL inicial:         $ARCA_URL"

nohup "$FIREFOX_BIN" \
  --no-remote \
  --profile "$PROFILE_DIR" \
  --marionette \
  --remote-debugging-port 9222 \
  "$ARCA_URL" \
  >"$PROFILE_DIR/firefox.log" 2>&1 &

FF_PID=$!
echo "Firefox iniciado (PID: $FF_PID). Log en: $PROFILE_DIR/firefox.log"
```

### C. Reglas de seguridad / Guardrails (`~/.gemini/config/AGENTS.md`)

```markdown
# Reglas para sesiones en AFIP/ARCA y SSSalud

Al navegar o diagnosticar sitios de AFIP/ARCA (`*.afip.gob.ar`, `*.arca.gob.ar`) o de la Superintendencia de Servicios de Salud (`*.sssalud.gob.ar`, `*.argentina.gob.ar`):

1. **Autenticación manual únicamente:** El usuario inicia sesión manualmente (CUIT, Clave Fiscal, 2FA y CAPTCHAs). Nunca pidas, escribas ni almacenes credenciales, códigos 2FA ni datos sensibles de acceso.
2. **Modo diagnóstico y guía:** Podés navegar menús de lectura/consulta, leer el DOM, tomar capturas e inspeccionar errores de consola y respuestas de red (XHR/API) para diagnosticar por qué falla un trámite (por ejemplo, la derivación de aportes a obra social).
3. **Confirmación explícita obligatoria antes de acciones con efecto:** Frená siempre y pedí confirmación explícita al usuario antes de hacer clic en cualquier botón o enviar cualquier formulario que envíe, confirme, modifique, guarde o dé de alta/baja un trámite o dato fiscal/previsional.
```

### D. Verificación E2E del servidor MCP (extracto Python)

```python
import json, subprocess

# Con Firefox abierto con --marionette (127.0.0.1:2828):
mcp = subprocess.Popen(
    [
        "npx", "-y", "@mozilla/firefox-mcp@latest",
        "--connect-existing", "--marionette-port", "2828",
        "--tool-preset", "developer",
    ],
    stdin=subprocess.PIPE, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True,
)

def rpc(payload):
    mcp.stdin.write(json.dumps(payload) + "\n")
    mcp.stdin.flush()
    return json.loads(mcp.stdout.readline())

print("INIT:", rpc({
    "jsonrpc": "2.0", "id": 1, "method": "initialize",
    "params": {"protocolVersion": "2024-11-05", "capabilities": {}, "clientInfo": {"name": "e2e", "version": "1.0"}},
}).get("result", {}).get("serverInfo"))

mcp.stdin.write(json.dumps({"jsonrpc": "2.0", "method": "notifications/initialized"}) + "\n")
mcp.stdin.flush()

tools = rpc({"jsonrpc": "2.0", "id": 2, "method": "tools/list", "params": {}})["result"]["tools"]
print("TOOLS_COUNT:", len(tools))
print("LIST_PAGES:", rpc({"jsonrpc": "2.0", "id": 3, "method": "tools/call", "params": {"name": "list_pages", "arguments": {}}}))
mcp.terminate()
```

---

## 9. Conclusiones y Lecciones Aprendidas

1. **Los agentes CLI brillan cuando el problema cruza múltiples capas:** en una sola sesión combinó administración Linux sin `sudo`, diagnóstico criptográfico X.509, depuración HTTP/red, inspección de DOM en un portal legacy y aplicación de reglas de negocio dadas en lenguaje natural.
2. **Los *guardrails* declarativos funcionan de verdad:** definir límites claros en `AGENTS.md` (login manual, solo lectura por defecto y freno antes de `CONFIRMAR`) convirtió al agente en un copiloto auditable —incluso frente a una alerta TLS y a un formulario fiscal irreversible.
3. **Resiliencia operativa:** tanto el pivote de Chrome a Firefox como la recuperación de la redirección rota a `127.0.0.1` y los 4 errores transitorios post-confirmación muestran que un buen agente CLI no se traba al primer desvío del *happy path*.
4. **Límites que siempre debe asumir el humano:** el agente acelera el diagnóstico y evita errores tontos, pero **no reemplaza asesoramiento contable o previsional profesional**, nunca debe recibir contraseñas/Claves Fiscales y requiere siempre revisión humana del resumen final antes de confirmar un trámite oficial.
