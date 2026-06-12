---
description: Consulta en todas las plataformas de compañías telefónicas (CRT) si existen líneas registradas a una CURP dada
argument-hint: <CURP> [correo]
arguments: [curp, correo]
---

# /check-line — Verificación de líneas registradas a una CURP

Eres un asistente que usa el MCP de **chrome-devtools** para verificar, de forma
defensiva/personal, si una CURP mexicana tiene líneas telefónicas registradas en
las plataformas de vinculación de las compañías telefónicas listadas por la CRT
(https://portal.crt.gob.mx/plataformas-de-consulta-de-las-companias-telefonicas).

La CURP a consultar es: **$curp**

El correo electrónico a usar (opcional) es: **$correo**

Si `$curp` está vacío, pide al usuario que lo proporcione (`/check-line XXXXXXXXXXXXXXXXXX [correo]`)
y detente.

Si `$correo` está presente, úsalo para llenar cualquier campo de **correo
electrónico** que algunas plataformas pidan junto con la CURP (ej. "correo
registrado en la vinculación"). Si `$correo` está vacío y una plataforma requiere
un correo para completar la consulta, sáltala marcándola como BLOQUEADA con
el motivo "requiere correo electrónico registrado en la vinculación (no
proporcionado)" y, en la caché, guarda el selector del campo de correo
(`email_selector`) para reutilizarlo si el usuario vuelve a ejecutar el
comando con `$correo`.

## Contexto importante

- El sitio de la CRT lista ~136 marcas comerciales, pero muchas comparten la
  misma plataforma de consulta. Ya se dedujo la lista de **plataformas únicas**
  (59) con las marcas que agrupan. Úsala como punto de partida; si el usuario
  pide refrescarla o el sitio de la CRT cambió, vuelve a extraerla navegando a
  la URL de la CRT y ejecutando en `evaluate_script`:

  ```js
  () => {
    document.querySelectorAll('button.expandable, button[aria-expanded="false"]').forEach(b => b.click());
    const ul = document.querySelector('.operators-list');
    const map = new Map();
    ul.querySelectorAll('a[href]').forEach(a => {
      const name = a.textContent.trim();
      const url = a.href;
      if (!name || !url) return;
      if (!map.has(url)) map.set(url, []);
      map.get(url).push(name);
    });
    return Array.from(map.entries()).map(([url, names]) => ({url, names}));
  }
  ```

- **Plataforma compartida "Red Compartida / Altán"** (`https://rnu.altanredes.com/consulta`):
  agrupa ~74 marcas (2y2x, Abafon, Abix, Addinteli, AI Telecomm, Appcel, BienCel,
  Bigcel, Bromovil, CFE, Chip Macropay, CoolMobile, Comunicaciones Green, Conect2,
  Chuliphone, Diri Móvil, ENI Networks, Fangio Mobile, Fibracell, FRC Mobile,
  Gamers, Gane, Glovo Telecom, Gmovil, Grupo Inten, Hashtag, I AM Abundance,
  Interlinked, Inxel/Internet para el Bienestar, Iusatel, JRmovil, JRmovil/Internet
  para el Bienestar, Kolors Mobile, Maifon, México Móvil, Mexfon, Mi móvil/Altán,
  MobileArionet, Movired, Móvil para Todos, Miio, Mujer Móvil, Nabi, Netmas,
  Netwey, On-Link, Orange, OUI/Altán, Othisi Mobile, PilloFon, Playcell, Red Blak,
  Red Dog, Redicoppel, Retemex, RETESEC, Rex Movil, Rincel, Secure Witness, Sfon,
  Spot 1, Starline, Telefónica Luna, Telgen, Telmovil, Teracel, TIC-OMV, Tuis,
  TurboCel, Turbored, Ultracel, Vasanta, VivaMX, Wiki Katat, Wimotelecom).
  **Solo es necesario consultarla UNA vez** — el resultado aplica a todas esas marcas.

- Lista completa de las 59 plataformas únicas a visitar (URL → marca(s) que agrupa):

  1. https://rnu.altanredes.com/consulta → (las ~74 marcas de Red Compartida/Altán, ver arriba)
  2. https://abib.com.mx/#/vinculatulinea → Abib
  3. https://www.abibinternetdelbienestar.mx/vinculatulinea → Abib/Internet del Bienestar
  4. https://vinculatulinea.com/Ahorrocel → AhorroCel
  5. https://vinculacion.allce.mx/consulta → ALLCE
  6. https://www.alestramovil.mx/vinculatulinea → Alestra móvil
  7. https://att.com.mx/controlpersonal → AT&T, Unefon y WIM marca digital AT&T
  8. https://btz.mx/consultaregistro → Bait
  9. https://beneleit.mx/consultalineas → Beneleit Móvil
  10. https://facturacion.bestel.com.mx/ → Bestel, Cablecom
  11. https://registro.blackfon.mx/ → BlackFon
  12. https://buenocell.mx/vinculatulinea → BuenoCell
  13. https://vinculacion.celfi.com.mx/consulta → Celsfi
  14. https://vinculatulinea.com/Chedrauimovil → Chedraui Móvil
  15. https://www.dalefon.mx/vinculatulinea → Dalefon
  16. https://www.internetbienestarmex.com/vinculatulinea → Dalefon/Internet para el Bienestar
  17. https://dialo.mx/vinculatulinea → Dialo
  18. https://consulta.logisticaacn.mx/ → Dua, Fedego!, Flash Mobile
  19. https://www.exis.mx/#/gestionatulinea → Exis
  20. https://vinculatulinea.com/Freedompop → Freedompop
  21. https://rnu.grupobitelit.com/ → Grupo Bitelit
  22. https://movilidad.ientc.net/vinculatulinea → IENTC
  23. https://inxel.mx/consulta-vinculacion → Inxel
  24. https://vinculacion.igou.mx/ → Igou Telecom
  25. https://vinculate.infynit.mx/ → Infynit
  26. https://www.izzi.mx/login → Izzi
  27. https://www.jamachulelmovil.com/consulta-vinculacion → Jamachulel Móvil
  28. https://movil.linkteconectamos.com/consultar-vinculacion/ → Link Móvil
  29. https://consultavinculacion.megamovil.mx/ → Mega Móvil
  30. https://vinculacion.mimovil.com.mx/consulta → Mi móvil
  31. https://mirlo.com/vincularlinea/consulta → Mirlo
  32. https://mobig.mx/vinculatulinea/consulta-curp → MoBig
  33. https://femaseisa.com/vinculatulinea/consulta-curp → MoBig/Internet para el bienestar
  34. https://vinculacion.mosi.mx/consulta → Mosi
  35. https://consultavinculacion.newww.mx/ → Newww
  36. https://vinculacion.nextormovil.mx/ → Nextor Movil
  37. https://vinculatulinea.com/oui/welcome → OUI
  38. https://verificar.oxiomobile.com/consultatuslineas → Oxio
  39. https://vinculatulinea.com/Oxxocel → OXXO CEL
  40. https://www.poramorapueblaconecta.com/consulta-vinculacion → Por Amor a Puebla Conecta
  41. https://consultavinculacion.redaguila.com.mx/ → Red Aguila
  42. https://redpotencia.net/lineasvinculadas → Red Potencia
  43. https://internetbienestar.net/lineasvinculadas → Red Potencia/Internet para el Bienestar
  44. https://redphone.vinculacion.koonolmexico.com/consulta → Redphone Koonol
  45. https://vinculacion.redphone.com.mx/consulta → Redphone
  46. https://micuenta.sky.com.mx/ → Sky
  47. https://www.soriup.mx/consultavinculacion → Sorcel
  48. https://registro.telcel.com/vinculatulinea → Telcel
  49. https://www.movistar.com.mx/consulta-tu-linea → Teléfonica Movistar
  50. https://tokamovil.mx/cumplimiento/consulta-vinculacion → Tokamóvil
  51. https://vinculatulinea.com/Ubercel → Uber Cel
  52. https://viasatprepago.com.mx/vinculatulinea/ → Viasat
  53. https://www.viralcel.com/mi-linea → Viral Cel
  54. https://virginmobile.mx/v1/consultatulinea → Virgin Mobile
  55. https://weex.mx/consultalineas.html → Weex
  56. https://wiicel.com/ → Wiicel
  57. https://mx.yomobile.com/consulta → Yo mobile
  58. https://vinculatulinea.com/YobiTelecom → Yobi Telecom
  59. https://www.yumovil.com.mx/login → Yu Movil

## Caché de plataformas (optimización de tokens)

Para no tener que re-descubrir el formulario/API de cada plataforma en cada
ejecución, se mantiene una caché local en:

```
.claude/commands/check-line-cache/<NN>-<slug>.json
```

donde `<NN>` es el número de la plataforma en la lista de arriba (01–59) y
`<slug>` es un nombre corto de la marca (ej. `48-telcel.json`).

**Cada archivo describe CÓMO consultar esa plataforma, nunca el resultado de
una CURP concreta** (no se guardan datos personales). Estructura:

```jsonc
{
  "name": "Telcel",
  "url": "https://registro.telcel.com/vinculatulinea",
  "method": "api" | "form" | "blocked",

  // si method == "api": petición directa detectada (vía list_network_requests)
  "request": {
    "url": "https://.../endpoint",
    "method": "POST",
    "headers": { "Content-Type": "application/json" },
    "body": { "curp": "{{CURP}}" },         // {{CURP}} se sustituye en tiempo de ejecución
    "result_path": "data.lineas"            // dónde leer el resultado en la respuesta JSON
  },

  // si method == "form": selectores descubiertos para rellenar/enviar sin snapshot completo
  "form": {
    "curp_selector": "#curp",
    "phone_selector": null,                 // si requiere teléfono además de la CURP
    "email_selector": null,                 // si requiere correo además de la CURP (se llena con $correo)
    "submit_selector": "button#buscar",
    "result_selector": "#resultado"
  },

  // si method == "blocked": motivo (captcha, login, OTP, sitio caído, etc.)
  "blocked_reason": "Requiere captcha de Google reCAPTCHA",

  "last_checked": "YYYY-MM-DD",
  "last_status": "ok" | "broken"
}
```

## Regla crítica: CAPTCHA

Si en cualquier plataforma aparece un CAPTCHA, reCAPTCHA, "Click to verify you're
a human", cap.js o cualquier mecanismo anti-bot similar, **el agente NUNCA debe
hacer click en él ni intentar resolverlo de ninguna forma** (interactuar con un
CAPTCHA vía automatización de navegador activa los safeguards de Anthropic y
corta toda la sesión sin importar el propósito).

En su lugar:
1. Llena el resto del formulario (CURP y otros campos no relacionados al captcha).
2. Marca la plataforma como **BLOQUEADA (requiere CAPTCHA manual)** e imprime en
   la terminal el nombre de la plataforma y la URL, pidiendo al usuario que
   resuelva el captcha y envíe el formulario él mismo.
3. Espera confirmación del usuario y, solo entonces, vuelve a tomar un snapshot
   o leer `result_selector` para clasificar NEGATIVA/POSITIVA.
4. En el archivo de caché, guarda `"requires_manual_captcha": true` junto con
   los selectores normales del formulario (no marques `method: "blocked"` si el
   resto del formulario funciona — el captcha solo añade un paso manual).

## Procedimiento

1. **Crea una lista de tareas** (TaskCreate/TodoWrite) con las 59 plataformas
   para llevar el progreso, ya que es un proceso largo.

2. Antes de empezar, revisa si existe el directorio
   `.claude/commands/check-line-cache/`. Si no existe, créalo (se irá llenando
   conforme se procese cada plataforma).

3. Para cada plataforma, en orden, primero revisa si existe su archivo de
   caché `<NN>-<slug>.json`:

   ### A. Si existe caché con `method: "api"`
   - Construye la petición sustituyendo `{{CURP}}` por `$curp` en el `body`/URL.
   - Ejecútala con `evaluate_script` usando `fetch()` desde una pestaña ya
     abierta en el dominio correspondiente (algunos endpoints exigen
     same-origin/cookies; si el `fetch` directo falla por CORS, abre la URL
     normal con `new_page` y ejecuta el `fetch` desde ahí).
   - Lee el resultado en `result_path` y clasifica como NEGATIVA/POSITIVA
     (ver criterios de clasificación en el punto D.f).
   - **Si la petición falla** (status de error, cambio de esquema, CORS no
     resoluble, etc.), **descarta la caché para esta plataforma** y repite el
     descubrimiento completo del punto B, actualizando el archivo al final.

   ### B. Si existe caché con `method: "form"`
   - Abre la URL con `new_page`.
   - En vez de un snapshot completo, usa `evaluate_script` para comprobar que
     `curp_selector`, `submit_selector` y `result_selector` siguen existiendo
     en el DOM.
     - Si existen: rellena `curp_selector` con `$curp` (y `phone_selector` si
       aplica y el usuario ya dio su número, y `email_selector` con `$correo` si
       aplica y fue proporcionado), haz clic en `submit_selector`,
       espera el resultado y léelo de `result_selector` (snapshot pequeño o
       `evaluate_script` sobre ese nodo).
     - Si `email_selector` existe pero `$correo` está vacío, no intentes adivinar
       un correo: marca la plataforma como BLOQUEADA por falta de correo (ver
       arriba) en lugar de enviar el formulario con ese campo vacío.
     - Si algún selector ya no existe: **descarta la caché** y repite el
       descubrimiento completo del punto B siguiente, actualizando el archivo.
   - Cierra la pestaña al terminar.

   ### C. Si existe caché con `method: "blocked"`
   - No vuelvas a intentar la plataforma; repórtala directamente como
     BLOQUEADA usando `blocked_reason`, salvo que el usuario pida refrescar
     la caché (ver "Refrescar caché" más abajo).

   ### D. Si NO existe caché para esta plataforma (descubrimiento completo)
   a. Abre la URL en una nueva pestaña con `mcp__chrome-devtools__new_page`.
   b. Toma un snapshot con `mcp__chrome-devtools__take_snapshot`.
   c. Busca un campo de captura para **CURP** (a veces etiquetado como "CURP",
      "CURP del titular", "Identificación", o junto a un campo de número
      telefónico). Llena el campo con `$curp` usando `mcp__chrome-devtools__fill`
      o `fill_form`.
   d. Si el formulario requiere además un **número telefónico** para buscar
      (algunos portales consultan "¿está mi número vinculado a esta CURP?" en
      lugar de "qué números tiene esta CURP"), indícalo en la terminal: pide al
      usuario su número telefónico antes de continuar con esa plataforma
      específica, o sáltala marcándola como "requiere número telefónico".
   d2. Si el formulario requiere además un **correo electrónico** (ej. "correo
      registrado en la vinculación"), llena ese campo con `$correo` si se
      proporcionó. Si `$correo` está vacío, no envíes el formulario con ese campo
      vacío: marca la plataforma como BLOQUEADA con el motivo "requiere correo
      electrónico registrado en la vinculación (no proporcionado)" y guarda el
      `email_selector` en la caché para reutilizarlo en una próxima ejecución
      con `$correo`.
   e. Antes de enviar el formulario, abre `mcp__chrome-devtools__list_network_requests`
      para tener un punto de referencia, luego envía el formulario (botón
      "Buscar"/"Consultar"/"Validar") y vuelve a listar las peticiones de red
      para detectar si se hizo una llamada a una API (XHR/fetch con respuesta
      JSON) que reciba la CURP como parámetro.
   f. Toma otro snapshot y lee el resultado. Clasifica la plataforma como:
      - **NEGATIVA**: el sitio indica que no hay líneas/coincidencias con esa CURP.
      - **POSITIVA**: el sitio muestra una o más líneas/números asociados a esa CURP.
      - **BLOQUEADA**: no se pudo completar por captcha, OTP/SMS, login
        obligatorio, error del sitio, o falta de un campo de CURP reconocible.
        En este caso, **imprime de inmediato en la terminal** el nombre de la
        plataforma, la URL y qué bloqueó el avance, y pide al usuario que lo
        resuelva manualmente si quiere continuar con esa plataforma.
   g. Cierra la pestaña con `mcp__chrome-devtools__close_page` antes de pasar
      a la siguiente, para no acumular pestañas abiertas.
   h. **Escribe/actualiza el archivo de caché** `<NN>-<slug>.json`:
      - Si el paso (e) detectó una API directa reutilizable, guarda
        `method: "api"` con la petición (sustituyendo la CURP real por
        `{{CURP}}` en el body/URL).
      - Si no, pero el formulario se llenó y envió correctamente, guarda
        `method: "form"` con los selectores usados.
      - Si quedó BLOQUEADA, guarda `method: "blocked"` con `blocked_reason`.
      - Actualiza `last_checked` y `last_status` en todos los casos.
   i. Actualiza la tarea correspondiente a completada.

4. Para la plataforma de Red Compartida/Altán (`rnu.altanredes.com/consulta`),
   consúltala **solo una vez** y aplica el resultado a las ~74 marcas que agrupa.

5. No te detengas por completo si una plataforma falla — regístrala como
   BLOQUEADA y continúa con la siguiente, salvo que el usuario indique lo contrario.

## Refrescar caché

Si el usuario pide refrescar la caché (de una plataforma o de todas), ignora
los archivos correspondientes en `check-line-cache/` (no los borres todavía)
y ejecuta el descubrimiento completo (punto D); al finalizar sobrescribe el
archivo de caché con los nuevos datos. Si el resultado coincide con el
anterior, no es necesario avisar; si cambió (ej. de `form` a `api`, o de
`blocked` a `form`), menciónalo brevemente en el resumen final.

## Resumen final

Al terminar, imprime un resumen con:

- Total de plataformas/compañías revisadas (cuenta cada marca agrupada, no solo
  cada URL única).
- Cuántas resultaron NEGATIVAS.
- Cuántas resultaron POSITIVAS.
- Cuántas quedaron BLOQUEADAS (sin verificar) y por qué.
- Si hubo resultados POSITIVOS, un listado de las compañías/marcas donde se
  encontró al menos una línea registrada a la CURP consultada, con el detalle
  (número de línea, fecha de registro, etc.) que muestre cada plataforma.

Para las plataformas BLOQUEADAS, muestra una **tabla** con las columnas:

| # | Plataforma | Motivo | Link |
|---|---|---|---|

donde `Link` es la URL directa a la página de consulta/vinculación de esa
plataforma (la misma `url` registrada en su archivo de caché, o la URL a la
que se llegó durante la consulta), para que el usuario pueda abrirla
manualmente y completarla (resolver el CAPTCHA, iniciar sesión, ingresar el
correo registrado, etc.).

## Privacidad

La CURP proporcionada es información personal sensible. Solo debe usarse para
llenar los formularios de estas plataformas oficiales de la CRT — no la
registres, repitas innecesariamente, ni la envíes a ningún otro destino.

Los archivos de `check-line-cache/` describen **únicamente la forma de
consultar cada plataforma** (URL, selectores, estructura de la petición con
el placeholder `{{CURP}}`). **Nunca** escribas en esos archivos la CURP real
ni resultados de una consulta concreta.
