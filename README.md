# <img src="https://api.iconify.design/fa6-solid/truck.svg?color=%2338bdf8" width="28" height="28" alt="Camión" /> Guayana Carga Express — Cotizador Inteligente con IA

Plataforma logística de **consolidación de carga y cotización instantánea** para rutas industriales y comerciales en Ciudad Guayana (Matanzas, Unare, Alta Vista, San Félix) y el Sur de Bolívar (Upata, Guasipati, Tumeremo).

> **Propuesta de Valor:** Ahorro de hasta un **40% en fletes** mediante consolidación de carga y tarifas transparentes al instante, eliminando regateos informales.

---

## <img src="https://api.iconify.design/fa6-solid/bullseye.svg?color=%2338bdf8" width="22" height="22" alt="Objetivo" /> 1er Avance: Cotizador Dinámico de Fletes

Se implementó una **Red Neuronal Densa (Regresión Tabular)** en **TensorFlow 2.21 / Keras 3.15** capaz de estimar el costo real de un flete en dólares (`USD`) considerando variables no lineales de la zona:

* **Rutas cubiertas:** Matanzas–Alta Vista, Unare–San Félix, Puerto Ordaz–Upata, San Félix–Upata, Puerto Ordaz–Guasipati y Puerto Ordaz–Tumeremo.
* **Flota soportada:** Camiones `350`, `NPR`, `Toronto` y `Gandola`.
* **Variables de entrada:** Ruta, tipo de camión, categoría de carga (`Comercial`, `Construccion`, `Industrial`), peso (`kg`), volumen (`m³`), porcentaje de consolidación (`0% - 40%`), temporada de lluvias y disponibilidad de carga de retorno.

### <img src="https://api.iconify.design/fa6-solid/chart-bar.svg?color=%2338bdf8" width="20" height="20" alt="Resultados" /> Resultados del Modelo (`cotizador_v1.keras`)
* **Dataset:** `2,000` registros sintéticos calibrados al mercado regional (`80%` entrenamiento / `20%` pruebas).
* **Arquitectura:** Capa `Normalization` + capas densas (`64 -> 32 -> 16 -> 1`) con activación `ReLU`, optimizador `Adam` y `EarlyStopping`.
* **Error Absoluto Medio (MAE) en pruebas:** **`±$7.67 USD`** (sin sobreajuste entre entrenamiento y validación).

#### Pruebas en vivo registradas:
| Escenario de prueba | Tarifa estimada por la IA |
| :--- | :---: |
| Flete urbano `350` (Unare – San Félix, carga comercial, sin consolidar) | **$53.95 USD** |
| Ferretería `NPR` consolidada al 35% (Puerto Ordaz – Upata, con retorno) | **$94.89 USD** |
| Carga pesada `Gandola` (Puerto Ordaz – Tumeremo, temporada de lluvias) | **$1,030.85 USD** |

---

## <img src="https://api.iconify.design/fa6-solid/folder.svg?color=%2338bdf8" width="22" height="22" alt="Carpeta" /> Estructura del Repositorio

```text
guayana-carga-express/
├── ml_notebooks/
│   ├── cotizador_guayana.ipynb   # Notebook de entrenamiento, gráficas y pruebas
│   ├── fletes_guayana.csv        # Dataset generado (2,000 registros)
│   ├── cotizador_v1.keras        # Modelo neuronal entrenado y listo para producción
│   └── columnas_modelo.json      # Esquema de columnas para inferencia
├── .gitignore
└── README.md
