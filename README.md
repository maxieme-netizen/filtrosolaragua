# Filtro de agua

Consola interactiva de simulación y monitoreo de proceso para un sistema híbrido de tratamiento, filtración y separación térmico-vacío de agua, diseñada con estética de consola técnica en tonos grises, bordes finos de `1px`, indicadores KPI con historial de eventos y alerta sonora vinculada a condiciones críticas (`CRÍTICO`).

**Creado por:** Maximiliano Esteban Maidana

---

## Características principales

* **Interfaz de consola técnica (`index.html`):** Diseño en escala de grises de alto contraste con ventanas de borde fino (`1px`), controles deslizantes en tiempo real y sinóptico SVG animado de etapas, válvulas, bypass y bombas.
* **Alarma sonora en condición crítica:** Cuando algún indicador o alarma pasa a estado **CRÍTICO** (rojo), la sirena sintetizada con Web Audio API (`tu-tu-tu-tu`) se activa de forma continua una vez armada y se detiene automáticamente al corregir la condición hacia `ALERTA` o `NORMAL`.
* **KPI e historial de turno:** Muestra en tiempo real la cantidad de alarmas activas, el acumulado histórico (desglosado por rojas y alertas), el estado de pantalla y el último evento registrado, con tabla de historial y botón para limpiar.
* **Doble modo de ejecución:** Funciona de manera autónoma en el navegador mediante su motor de cálculo en JavaScript y puede conectarse opcionalmente a un backend en Python (`FastAPI`) en `/api/simular` cuando se sirve desde servidor HTTP.

---

## Estructura del repositorio

```text
.
├── index.html      # Interfaz HMI, lógica de simulación local, KPI, historial y sirena Web Audio
├── backend.py      # (Opcional) Servidor FastAPI con modelo de cálculo en /api/simular
└── README.md       # Documentación del proyecto
