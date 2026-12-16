# 🟪 RUMPGESTKERLAGT // GEOMETRÍA DISCRETA DE 360 CARAS Y CONSTANTE τ₃₆₀ (`DOC-MAT-01.0`)

> **PROTOCOLO DE CANON ABIERTO (CC0 — DOMINIO PÚBLICO):**  
> *Base histórica fija de Rumptkgest (1890–1929); libre expansión a partir de 1930. Estándar metrológico, trigonometría discreta y guía pedagógica liberados bajo Dominio Público (CC0 1.0).*

## 🧭 Propósito Ideológico y Técnico (Contra la Ficción del Infinito)
**«El círculo continuo con infinitos decimales nunca ha sido fabricado ni medido por nadie; en un universo cuantizado y en fábricas reales, toda curva es un polígono finito.»**  
Dentro de la doctrina de **Ingeniería de Cero Error** de **Rumptkgest / Kvant-Verk**, se abole tanto la constante incompleta $\pi$ (media vuelta) como la abstracción inalcanzable de los decimales infinitos. En su lugar, se decreta como estándar único el **Polígono / Prisma Regular de 360 Caras Exactas** con constante de vuelta cerrada **$\tau_{360} = 6.2831$**, unificando en un solo sistema la geometría, la manufactura mecánica, la programación y el calendario civil (**UNIX-360**).

---

## 1. Paso a Paso: ¿Por qué exactamente 360 caras (y no 100 ni $\infty$)?

Cuando se diseña un sistema de medición desde primeros principios, el número de divisiones de una vuelta completa debe cumplir tres condiciones simultáneas: **suavidad física**, **divisibilidad aritmética** y **determinismo industrial**.

1. **El límite físico de Planck y el taller real:** En la naturaleza (cuantizada a escala de longitud de Planck, $\ell_P$) y en cualquier torno, impresora 3D o pantalla digital, los círculos continuos no existen. Si intentas fabricar un círculo usando $\pi$ o $\tau$ continuos, cada máquina redondea los decimales de forma distinta, generando micro-desfases acumulados. Fijar **360 caras planas reales** elimina la ambigüedad: cada cara tiene una medida exacta, verificable con calibrador y replicable al milímetro en cualquier fábrica.
2. **La constante exacta de vuelta ($\tau_{360} = 6.2831$):**
   * En lugar de usar $\pi$ (que obliga a multiplicar y dividir por $2$ en cada fórmula porque solo mide media vuelta), adoptamos **$\tau$** (una vuelta completa).
   * Al calcular el perímetro real de un polígono regular de **360 lados** inscrito en un radio $r = 1$, el resultado es $360 \cdot 2 \sin(0.5^\circ) = 6.2831054...$, que se fija por ley metrológica en **`6.2831`**.
   * **Margen de error controlado:** Frente al continuo teórico ($6.2831853...$), la diferencia es de apenas **$0.00127\%$** (menos de `0.04 mm` en una rueda de un metro de diámetro), a cambio de **cero varianza de redondeo** entre ingenieros y computadoras.
3. **Máxima divisibilidad sin fracciones periódicas:** A diferencia de dividir la vuelta en `100` o `1000` partes (donde dividir un pastel o un engranaje en $3$, $6$ o $12$ partes produce decimales infinitos como $33.333...$), el número **`360`** es altamente compuesto: se divide de forma exacta entre $2, 3, 4, 5, 6, 8, 9, 10, 12, 15, 18, 20, 24, 30, 36, 40, 45, 60, 72, 90, 120$ y $180$.
4. **Sincronía total con el tiempo civil (`UNIX-360`):** Un grado del polígono (`1/360` de vuelta) equivale exactamente a **1 día** del calendario civil de 360 días, y un sector de `30 caras` equivale a **1 mes exacto**.

---

## 2. Cómo enseñar matemáticas desde cero bajo esta perspectiva

Enseñar trigonometría y geometría tradicional obliga a los estudiantes a memorizar fórmulas duplicadas ($2\pi r$) y convertir mentalmente entre grados y radianes irracionales ($\pi/6$, $\pi/4$, $\pi/2$). Con el estándar de **360 Caras**, el aprendizaje se vuelve tangible en cuatro pasos:

### Paso 1: Empezar por el Polígono Tangible (De 6 a 360 caras)
* **En clase:** En lugar de dibujar un círculo mágico con compás y decir "esto mide $3.14159...$ veces su diámetro", el estudiante construye primero un **hexágono** ($6$ caras, perímetro $= 6.0000\,r$), luego un **dodecágono** ($12$ caras, perímetro $= 6.2116\,r$) y finalmente ve cómo al llegar a **360 caras** el perímetro converge y se detiene en **`6.2831 r`**.
* **Resultado pedagógico:** El alumno entiende con sus propios ojos de dónde sale el número `6.2831` sin actos de fe ni memorización.

### Paso 2: Abolir $\pi$ y los Radianes Fraccionarios
* **Fórmulas limpias:**
  * Perímetro de la vuelta: $P = \tau_{360} \cdot r = 6.2831 \cdot r$
  * Área del polígono de 360 caras: $A = \frac{1}{2} \tau_{360} \cdot r^2 = 3.14155 \cdot r^2$
* **Fracciones naturales de vuelta:** Un cuarto de vuelta es literalmente $\frac{1}{4}\tau_{360}$ (`90` caras); un tercio es $\frac{1}{3}\tau_{360}$ (`120` caras); un doceavo (un reloj o un mes) es $\frac{1}{12}\tau_{360}$ (`30` caras).

### Paso 3: Trigonometría Directa por Índice de Vértice (`seno360` y `coseno360`)
* En programación y cálculo técnico, se elimina la necesidad de meter $\pi$ o $\tau$ dentro de las funciones trigonométricas.
* Las funciones **`seno360(v)`** y **`coseno360(v)`** reciben directamente el número de vértice $v \in [0, 359]$ (la coordenada vertical y horizontal del vértice $v$ en la tabla maestra de 360 posiciones):
  * `coseno360(0) = 1`, `seno360(0) = 0` (Vértice de arranque).
  * `coseno360(90) = 0`, `seno360(90) = 1` (Un cuarto de vuelta).
  * `coseno360(180) = -1`, `seno360(180) = 0` (Media vuelta).
* **Ventaja computacional:** En lugar de calcular series infinitas en cada cuadro de una simulación o radar orbital, el procesador lee directamente una tabla cerrada de 360 valores exactos.

### Paso 4: Unificación con las Demás Ciencias (*Isomorfismo Kvant-Verk*)
Una vez que el estudiante domina el ciclo de **360 caras**, aplica exactamente la misma estructura mental a todo lo demás sin cambiar de herramientas:
* **En Calendario (`UNIX-360`):** Un año son 360 pasos de 1 día.
* **En Astronomía (`Proyector Tri-Marco`):** La brújula celeste divide el horizonte en los mismos 360 vértices.
* **En Música (`19-TET`):** Así como el espacio se discretiza en 360 pasos exactos para eliminar errores de fabricación, la octava sonora se discretiza en 19 pasos exactos para eliminar las desafinaciones del piano tradicional.

---

## 📜 Licencia (CC0 1.0 Universal)

Este documento, la constante metrológica $\tau_{360} = 6.2831$ y su metodología pedagógica se publican bajo **Dominio Público (CC0)** dentro del proyecto **Rumptkgest / Kvant-Verk**.
