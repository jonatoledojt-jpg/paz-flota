# PAZ Flota — demo de telemetría y diagnóstico de flota

App web (PWA) de **Paz Services** para mostrar telemetría y diagnóstico de una flota de camiones **Mercedes Actros**, leída por **CAN**. Es la cara visible de un proyecto propio de lectura a bordo con **ESP32 + CAN**.

**App en vivo:** https://jonatoledojt-jpg.github.io/paz-flota/

---

## Alcance (importante)

- **Solo lectura.** El sistema **escucha** el bus CAN del camión: no escribe, no codifica, no borra, no flashea. Idea: *llegar, conectar el ESP32 al bus, leer*; al desconectar, el camión queda igual.
- **Esta demo usa datos simulados / de muestra.** Sirve para mostrar cómo se vería la plataforma. Las señales reales salen de la electrónica del propio camión; aquí se simulan para la presentación.

## Qué muestra (pantallas)

1. **Flota** — panel con los camiones, estado, puntaje y ubicación.
2. **Conductor Experto** — puntaje de conducción por chofer (frenadas, revoluciones, ralentí, velocidad, anticipación) + radar.
3. **Telemetría** — medidores del motor en vivo (RPM, temperaturas, presiones, AdBlue, voltaje) y tendencia de RPM/velocidad.
4. **Captura de fallas** — códigos DTC **por camión** (activos, intermitentes, históricos) con descripción.
5. **Diagnóstico remoto** — caso de falla **intermitente** correlacionada con el camino (no con la temperatura).

## Estructura del proyecto

Todo el front está en **un solo archivo**:

- **`index.html`** — contiene el diseño (`<style>` CSS), la estructura (`<body>`) y toda la lógica y datos (`<script>` JavaScript). **Es el único archivo que hay que tocar para revisar o mejorar la app.**
  - Datos de ejemplo en los arreglos: `FLEET` (camiones), `DRIVERS` (choferes), `FAULTS_BY_TRUCK` (fallas por camión), `GA` (medidores).
  - Funciones `render*` / `draw*` dibujan cada vista; `tick()` actualiza los valores simulados cada segundo.
- **`manifest.json`**, **`sw.js`**, **`icon-*.png`** — hacen que se instale como app y funcione sin señal (PWA). No hace falta tocarlos para cambios de contenido.

## Cómo correrla localmente

Abrir `index.html` en el navegador basta para ver la app. Para probar la PWA completa (service worker), servir la carpeta:

```bash
python -m http.server 8000
# luego abrir http://localhost:8000
```

## Cómo mejorarla (para colaboradores / IAs)

- Editar **`index.html`**. Mantener dos cosas: el carácter de **demo con datos simulados** (no presentar datos simulados como reales) y el **alcance solo lectura**.
- Textos de la interfaz en **español**.
- Si cambias algo que el navegador cachea, **sube la versión** de `CACHE` en `sw.js` (`paz-flota-vN`) para que los teléfonos tomen la versión nueva.

## Despliegue

GitHub Pages sirve la rama `master` (raíz). Para publicar cambios:

```bash
git add -A
git commit -m "..."
git push
```

---

*Paz Services · Siempre Innovando*
