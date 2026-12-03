# Observatorio Socioeconómico ODS 1 — Trilogía de Sistemas Inteligentes

Plataforma web interactiva y suite académica desarrollada para el curso de **Sistemas Inteligentes** (Facultad de Ingeniería de Sistemas e Informática — **UNMSM**), alineada al **ODS 1: Fin de la Pobreza** de la Agenda 2030.

El proyecto integra y contrasta **tres paradigmas de Inteligencia Artificial** aplicados a la clasificación socioeconómica multidimensional y la focalización de subsidios sociales:

1. **Sistema Experto Determinista (CLIPS)** — 30 reglas de producción en 3 capas de prioridad (*salience*).
2. **Sistema de Inferencia Difusa tipo Mamdani** — 27 reglas difusas con defusificación por centroide puro.
3. **Machine Learning Supervisado** — Comparativa de 5 algoritmos sobre microdatos reales del BID y simulador interactivo *Softmax* en vivo.

---

## Tabla de Contenidos

- [Arquitectura y Módulos del Proyecto](#arquitectura-y-módulos-del-proyecto)
  - [1. Sistema Experto Determinista (CLIPS)](#1-sistema-experto-determinista-clips)
  - [2. Sistema de Inferencia Difusa Mamdani](#2-sistema-de-inferencia-difusa-mamdani)
  - [3. Machine Learning Supervisado](#3-machine-learning-supervisado)
  - [4. Aplicación Web Interactiva](#4-aplicación-web-interactiva)
- [Comparativa de los Tres Paradigmas](#comparativa-de-los-tres-paradigmas)
- [Estructura del Repositorio](#estructura-del-repositorio)
- [Vista Previa Local](#vista-previa-local)
- [Ejecución de Cuadernos en Google Colab](#ejecución-de-cuadernos-en-google-colab)
- [Despliegue en Vercel](#despliegue-en-vercel)

---

## Arquitectura y Módulos del Proyecto

### 1. Sistema Experto Determinista (CLIPS)

* **Archivo fuente:** [`cse_sistema_experto.clp`](./cse_sistema_experto.clp) (e integrado en tiempo real en [`app.js`](./app.js)).
* **Fuentes normativas y datos:** Formato S100 (R.M. N.° 069-2024-MIDIS) y microdatos **INEI — ENAHO 2025** (Módulos 100, 200 y Sumaria).
* **Motor de inferencia:** Encadenamiento hacia adelante (*forward chaining*) con **30 reglas de producción (`defrule`)** organizadas en 3 capas de prioridad (`salience`):
  * **Capa 1 (`salience 100`, R01–R08):** Derivación de hechos base (tramo de gasto per cápita respecto a la Línea de Pobreza Extrema *LPE* y Línea de Pobreza Total *LPT*, tasa de dependencia demográfica y condición de hacinamiento).
  * **Capa 2 (`salience 50 y 45`, R09–R20):** Detección y ponderación de privaciones multidimensionales del INEI (piso de tierra, hacinamiento, electricidad, agua, saneamiento, combustible sólido e internet).
  * **Capa 3 (`salience 40 a 10`, R21–R30):** Emisión del dictamen oficial CSE (*Pobreza Extrema*, *Pobreza No Extrema*, *No Pobre*), nivel de vulnerabilidad y alertas de gestión.

### 2. Sistema de Inferencia Difusa Mamdani

* **Cuaderno académico:** [`sistema_difuso_pobreza_ods1.ipynb`](./sistema_difuso_pobreza_ods1.ipynb).
* **Motor web:** Implementado 100% *client-side* en [`app.js`](./app.js) con gráficas SVG dinámicas en tiempo real.
* **Variables de entrada (3):**
  1. **Ratio de Cobertura de la Canasta Básica (`R_Gasto`, 0–250%):** *Crítico*, *Vulnerable*, *Suficiente*.
  2. **Índice de Carencias de Vivienda y Servicios (`ICVS`, 0–9 pts):** *Bajo*, *Moderado*, *Severo*.
  3. **Tasa de Dependencia Familiar (`TD`, 0–3.0 dep/activo):** *Baja*, *Media*, *Alta*.
* **Variable de salida (1):**
  * **Índice de Vulnerabilidad Socioeconómica (`IVS`, 0–100%):** *Baja*, *Media*, *Alta*, *Urgente*.
* **Inferencia:** Matriz completa de **27 reglas difusas (R01–R27)** con operadores Mamdani (`min` para intersección/implicación, `max` para agregación) y defusificación por **centroide (baricentro puro)**.
* **Aporte clave:** Supera el *efecto acantilado* de las reglas binarias. En el **Caso 4 (Paradoja Multidimensional)**, un hogar que supera la línea monetaria pero carece de servicios básicos y presenta hacinamiento es excluido por el sistema determinista, mientras que el sistema difuso detecta su vulnerabilidad estructural y le asigna protección gradual.

### 3. Machine Learning Supervisado

* **Cuaderno académico:** [`ml_pobreza_ods1.ipynb`](./ml_pobreza_ods1.ipynb).
* **Dataset:** Banco Interamericano de Desarrollo (BID) — *Costa Rican Household Poverty Level Prediction* (`train.csv`: 9,557 registros individuales agrupados en **2,973 hogares únicos** con 143 variables y 4 clases objetivo: *Pobreza Extrema*, *Pobreza Moderada*, *Hogar Vulnerable*, *No Vulnerable*).
* **Flujo metodológico en Google Colab:**
  * Preprocesamiento libre de fuga de datos (*data leakage*) con `Pipeline` y balanceo de clases mediante **SMOTE**.
  * Entrenamiento y comparación de **5 algoritmos supervisados**: Regresión Logística Multinomial, Árbol de Decisión, Random Forest (optimizado con `GridSearchCV`), Gradient Boosting y Red Neuronal MLP.
  * Evaluación rigurosa con **Macro F1-Score**, **Macro Recall**, validación cruzada estratificada y matriz de confusión (evitando el sesgo de *Accuracy* ante clases desbalanceadas).
* **Integración Web (`#machine-learning`):** Simulador interactivo en vivo con **Regresión Logística Multinomial Softmax** utilizando los pesos reales entrenados sobre `train.csv` (10 variables clave), distribución de probabilidades $P(y = k \mid x)$ en tiempo real y ranking de factores más correlacionados (Pearson).

### 4. Aplicación Web Interactiva

* **Archivos:** [`index.html`](./index.html), [`style.css`](./style.css) y [`app.js`](./app.js).
* **Tecnologías:** HTML5 semántico, CSS3 moderno (diseño responsivo, estética *dark/glassmorphism*) y JavaScript Vanilla puro, sin frameworks ni backend requerido.
* **Secciones incluidas:**
  * **Inicio y Selector Rápido de Casos ENAHO:** 4 casos precargados (*Rural Crítico*, *Urbano Vulnerable*, *Consolidado* y *Paradoja*).
  * **Comparativa Dual:** Contraste lado a lado entre el dictamen determinista y el índice continuo Mamdani.
  * **Laboratorio de Sistema Experto:** Evaluación paso a paso de las 3 capas de reglas.
  * **Laboratorio de Sistema Difuso:** Deslizadores en vivo, fusificación, activación de reglas, agregación y curva del centroide en SVG.
  * **Laboratorio de Machine Learning:** Simulador Softmax con 4 perfiles preestablecidos, barras de probabilidad, correlaciones y tabla comparativa de balanceo de clases.
  * **Módulo de Auditoría y Dictamen Social Oficial:** Generación automática de informe técnico auditable con marcas de tiempo y copiado en un clic.

---

## Comparativa de los Tres Paradigmas

| Dimensión | 1. Sistema Experto (CLIPS) | 2. Sistema Difuso (Mamdani) | 3. Machine Learning Supervisado |
| :--- | :--- | :--- | :--- |
| **Base de conocimiento** | 30 reglas deterministas escritas por expertos | 27 reglas difusas + funciones de pertenencia | Aprendizaje automático desde 2,973 hogares (143 vars) |
| **Manejo de fronteras** | Corte binario estricto (*efecto acantilado*) | Transición continua (grados $\alpha$ y centroide) | Probabilidades calibradas por clase (*Softmax* / Ensambles) |
| **Escalabilidad** | Baja (mantenimiento manual de reglas) | Media (explosión combinatoria con muchas variables) | **Alta** (+100 variables y patrones no lineales) |
| **Métrica / Salida** | Dictamen categórico + alerta normativa | Índice de Vulnerabilidad Social (0–100%) | Macro F1-Score, Macro Recall, Matriz de Confusión y $P(y=k)$ |

---

## Estructura del Repositorio

```text
.
├── index.html                           # Interfaz web principal del Observatorio ODS 1
├── style.css                            # Estilos responsivos (glassmorphism / modo oscuro)
├── app.js                               # Motores JS: Sistema Experto, Difuso Mamdani y ML Softmax
├── cse_sistema_experto.clp              # Base de conocimiento original en CLIPS (30 reglas, 3 capas)
├── sistema_difuso_pobreza_ods1.ipynb    # Cuaderno Google Colab del Sistema Difuso Mamdani
├── ml_pobreza_ods1.ipynb                # Cuaderno Google Colab de Machine Learning Supervisado
├── .gitignore                           # Exclusiones de archivos temporales y caché
└── README.md                            # Documentación integral del proyecto
```

---

## Vista Previa Local

Como la aplicación corre **100% en el navegador (sitio estático)**, puedes probarla localmente con cualquiera de estas opciones:

```bash
# Opción 1: Python
python -m http.server 8080

# Opción 2: Node.js (sin instalar nada)
npx serve .
```

Luego abre [http://localhost:8080](http://localhost:8080) (o el puerto indicado por `serve`) en tu navegador.

---

## Ejecución de Cuadernos en Google Colab

1. Ingresa a [Google Colab](https://colab.research.google.com/).
2. Selecciona **Archivo > Subir cuaderno** y carga:
   * `sistema_difuso_pobreza_ods1.ipynb` (Sistema Difuso Mamdani, gráficas de membresía, 4 corridas y superficie 3D).
   * `ml_pobreza_ods1.ipynb` (Pipeline ML, SMOTE, 5 modelos supervisados, `GridSearchCV` y métricas).
3. Ejecuta **Entorno de ejecución > Ejecutar todas**.

---

## Despliegue en Vercel

Al ser un proyecto estático puro (HTML, CSS y JS sin paso de compilación), el despliegue en **Vercel** toma menos de 2 minutos:

### Opción A: Desde GitHub (Recomendado — Despliegue Continuo)

1. Sube este proyecto a un repositorio en tu cuenta de **GitHub**.
2. Ingresa a [vercel.com](https://vercel.com/) e inicia sesión con tu cuenta de GitHub.
3. Haz clic en **Add New... > Project** e importa tu repositorio.
4. En la configuración del proyecto deja los valores por defecto:
   * **Framework Preset:** `Other`
   * **Root Directory:** `./`
   * **Build Command:** *(vacío)*
   * **Output Directory:** *(vacío)*
5. Haz clic en **Deploy**. Vercel publicará tu sitio con HTTPS automático y lo actualizará en cada `git push`.

### Opción B: Desde la terminal con Vercel CLI

```bash
npx vercel
```

Sigue las instrucciones en pantalla (iniciar sesión, confirmar el directorio actual y desplegar). Para pasar a producción:

```bash
npx vercel --prod
```

---

## Créditos

Desarrollado para el curso de **Sistemas Inteligentes** — Facultad de Ingeniería de Sistemas e Informática (FISI), **Universidad Nacional Mayor de San Marcos (UNMSM)**.
