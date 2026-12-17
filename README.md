# 🟪 RUMPGESTKERLAGT // GEOMETRÍA DISCRETA P-360, CONSTANTE τ₃₆₀ Y RELOJ CARTESIANO 24H (`TAU`)

> **PROTOCOLO DE CANON ABIERTO (CC0 — DOMINIO PÚBLICO):**  
> *Base histórica fija de Rumptkgest (1890–1929); libre expansión a partir de 1930. Estándar metrológico, reloj trigonométrico de una sola vuelta y guía pedagógica liberados bajo Dominio Público (CC0 1.0).*

## 🧭 Propósito Ideológico y Técnico (Contra el Círculo Infinito y el Parche AM/PM)
**«En la física real no existen círculos continuos de infinitos decimales ni días partidos en dos mitades artificiales con el 12 saltando al 1.»**  
Dentro de la doctrina de **Ingeniería de Cero Error** de **Rumptkgest / Kvant-Verk**, este repositorio unifica la teoría metrológica y su demostración práctica en tiempo real:

1. **Poliedro Discreto de 360 Caras (`τ₃₆₀ = 6.2831`):** Renuncia al círculo abstracto e infinito (cuya precisión es indiscernible del límite experimental de `11 ppm` de la constante gravitacional $G$) y decreta como estándar único un polígono/prisma regular de **360 vértices medibles** (`12.7 ppm`), eliminando para siempre los micro-desfases de redondeo en fábricas y código.
2. **Sentido Cartesiano Real (Antihorario):** Alinea las manecillas con el plano trigonométrico estándar: arranca en **`0° / 360°`** sobre el eje `+X` (derecha) y avanza en sentido antihorario hacia **`90°`** (`+Y` arriba), **`180°`** (`-X` izquierda) y **`270°`** (`-Y` abajo).
3. **Esfera Solar Única (`0` a `23`, 1 Día = 1 Vuelta = `1 τ`):** Elimina el parche de AM/PM y el salto del 12 al 1. Cada ciclo diario completo va de **`00:00:00`** (`0°`) a **`23:59:59`** (`359.99°`), donde cada hora equivale exactamente a **`15°` de rotación terrestre** (`1/24 τ`) y cada minuto de manecilla horaria a **`0.25°`**.

* **Aplicación Interactiva en Vivo:** `https://github.io`
* **Ensayo Técnico Asociado (Substack):** *El círculo perfecto no existe (y renunciar a él simplificaría toda la ingeniería)* (`https://substack.com`)
* **Índice Maestro de Proyectos:** `https://github.com`
* **Folio de Referencia:** `DOC-MAT-01.0` · Estándar de Ingeniería de Cero Error.

---

## ✨ Características del Reloj Cartesiano 24H (`index.html`)

* **Motor Ligero de ~4.7 KB:** Un único archivo `index.html` en HTML5 Canvas y JavaScript puro sin librerías externas ni primitivas circulares (`arc()`).
* **Telemetría Simultánea:** Muestra en tiempo real el ángulo exacto de rotación terrestre (`0° – 360°`), la fracción de vuelta completa en **Tau (`0.0000 τ – 1.0000 τ`)** y la hora continua (`00:00:00 – 23:59:59`).
* **Acelerador Temporal:** Incluye modos `1× Real`, `60×` (`1 seg = 1 min`) y `1200×` para verificar la sincronía geométrica de las tres manecillas.

---

## 1. Paso a Paso: ¿Por qué exactamente 360 caras (y no 100 ni $\infty$)?

1. **El límite físico de Planck y el taller real:** En la naturaleza (cuantizada a escala de longitud de Planck, $\ell_P$) y en cualquier torno, impresora 3D o pantalla digital, los círculos continuos no existen. Fijar **360 caras planas reales** elimina la ambigüedad: cada cara tiene una medida exacta, verificable con calibrador y replicable al milímetro en cualquier fábrica.
2. **La constante exacta de vuelta ($\tau_{360} = 6.2831$):**
   * En lugar de usar $\pi$ (que obliga a multiplicar y dividir por $2$ en cada fórmula porque solo mide media vuelta), adoptamos **$\tau$** (una vuelta completa).
   * Al calcular el perímetro real de un polígono regular de **360 lados** inscrito en un radio $r = 1$, el resultado es $360 \cdot 2 \sin(0.5^\circ) = 6.2831054...$, fijado por ley metrológica en **`6.2831`** (un margen de apenas **$0.00127\%$**, equivalente a `0.04 mm` en una rueda de 1 metro de diámetro).
3. **Máxima divisibilidad sin fracciones periódicas:** A diferencia de dividir la vuelta en `100` partes (donde dividir un engranaje en $3$, $6$ o $12$ partes produce decimales infinitos), el número **`360`** tiene **24 divisores exactos** ($2, 3, 4, 5, 6, 8, 9, 10, 12, 15, 18, 20, 24, 30, 36, 40, 45, 60, 72, 90, 120$ y $180$).
4. **Sincronía total con el tiempo civil (`UNIX-360`):** Un grado del polígono (`1/360` de vuelta) equivale exactamente a **1 día** del calendario civil de 360 días, y un sector de `30 caras` equivale a **1 mes exacto**.

---

## 2. Cómo enseñar matemáticas desde cero bajo esta perspectiva

* **Empezar por el Polígono Tangible (De 6 a 360 caras):** En lugar de dibujar un círculo mágico y decir "esto mide $3.14159...$ veces su diámetro", el estudiante construye primero un **hexágono** ($6$ caras, perímetro $= 6.0000\,r$), luego un **dodecágono** ($12$ caras, perímetro $= 6.2116\,r$) y comprueba cómo al llegar a **360 caras** el perímetro converge en **`6.2831 r`**.
* **Sumar ángulos sin símbolos estorbosos:** Se operan los vértices directamente (`90 + 45 = 135`) y se multiplica por `6.2831 / 360` únicamente al final, cuando se necesita convertir el giro en longitud física real.

---

## 📜 Licencia (CC0 1.0 Universal)

Este código fuente, el reloj cartesiano 24H `P-360`, la constante metrológica $\tau_{360} = 6.2831$ y su metodología pedagógica se publican bajo **Dominio Público (CC0)** dentro del proyecto **Rumptkgest / Kvant-Verk**.
