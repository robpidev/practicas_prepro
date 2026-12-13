# Arreglos pendientes del informe (checklist)

Todo lo que hay que corregir en `inf/`, derivado de la evaluación técnica (`inf/revition.pdf`) más
las inconsistencias encontradas al contrastar el texto con las tablas y los notebooks.

**Progreso: 15 / 78** (15 hechos · 63 pendientes)

## Estado de la revisión (auditoría del 12 dic 2026)

Verificado ítem por ítem contra el informe compilado (`latexmk`, 72 pp, sin errores).
En la versión impresa, **página del PDF − 1 = página impresa** (pdf 49 → impresa 48; pdf 66 → 65).

| Veredicto | Nº | Significado |
|---|---|---|
| ✅ | 57 | Afirmación del revisor confirmada en el documento |
| 🔎 | 18 | Hallazgo propio, no citado por el revisor |
| ⚠️ | 2 | Referencia imprecisa (tabla/ecuación/página equivocada) |
| ❌ | 1 | Afirmación falsa: el defecto no existe |

**Hallazgo principal.** El «0,12 mm» que el revisor atribuye a la ecuación (189) **no existe**. El
`.tex` dice `0.1^2/3`; la capa de texto del PDF pega el exponente al número y produce `+ 0.12`. Quien
revisó leyó texto extraído, no la página compuesta. El recálculo de 73,65 µm y el «rehacer las
Tablas 18 y 19» quedan sin objeto. Lo único válido de ese punto: el **0,10 mm no tiene origen
documental citado**.

**Referencias erróneas del revisor** (el contenido es correcto, el número no):

| Dice | Es |
|---|---|
| Tabla 2 (media de tres posiciones, +33,33 µm) | **Tabla 3** (p. 35) |
| Ecuación (75), «velocidad acústica» | **Ecuación (72)**; (75) es `u_c²(d)` de PC-029 |
| pp. 50–58 (comparador) | **pp. 49–57** |
| pp. 59–64 (ultrasónico) | **pp. 59–63** |

## Convenciones

- `PR/` = `inf/c3-calibration/pie-de-rey/` · `RC/` = `inf/c3-calibration/reloj-comparador/` ·
  `UT/` = `inf/c3-calibration/ultrasonido/` · `NB/` = notebooks de la raíz
- Páginas = numeración **impresa** del informe
- **P1** bloquea la conclusión · **P2** numérico/estructural · **P3** documental
- Etiquetas: ✅ confirmado · 🔎 hallazgo propio · ⚠️ referencia imprecisa · ❌ falso

---

## A. Pie de rey Mitutoyo 530-115

### A1. Modelo térmico

- [x] **A1.1** · p. 38–39 · P1 · ✅
  - **Problema:** doble corrección térmica. `VPC` dilata el bloque a *T* y `PC` reduce la indicación a 20 °C, así que en *D* se suman (−2αLΔT).
  - **Cambio:** en `NB/Pide de rey calibracion` (celda `VPC`/`PC`): `L_ref = VP + c_cert`; `PC = X̄(1−αΔT)`; `err = PC − L_ref`.
  - **Verificación:** 150 mm pasa de 28,2 a **30,7 µm**.

- [x] **A1.2** · p. 38–39 · P1 · ⚠️
  - **Problema:** el texto desarrolla *D* y afirma que los términos térmicos "se cancelan" (falso con esas fórmulas). Las ecuaciones (97)–(100) citadas por el revisor **coinciden exactamente** con las del informe.
  - **Cambio:** reescribir el desarrollo en `PR/p3-reduccion.tex` con una sola corrección, sin hipótesis de cancelación.
  - **Ojo:** el revisor sitúa el +33,33 µm en la Tabla 2; está en la **Tabla 3**.

- [ ] **A1.3** · p. 38–39 · P2 · ✅
  - **Problema:** no hay comprobación de signos trazable.
  - **Cambio:** añadir verificación simbólica (sympy) de `e-termal`→`e-model` en el notebook.

- [ ] **A1.4** · p. 38–39 · P1 · ✅
  - **Problema:** no se declara la temperatura de referencia de cada corrección.
  - **Cambio:** fijar T₀ = 20 °C para indicación y patrón en `PR/p2-modelo.tex` y `p3-reduccion.tex`.

- [ ] **A1.5** · p. 38–39 · P2 · 🔎
  - **Problema:** `p2-modelo` mezcla ΔT_i y δT; el modelo final no coincide con el presupuesto.
  - **Cambio:** reordenar la deducción (ΔT_i, δα, δT) y cuadrar con `sigma-final`.

### A2. Tablas derivadas

- [x] **A2.1** · p. 39 · P1 · ✅
  - **Problema:** Tabla 4 con errores mal calculados.
  - **Cambio:** regenerar `PR/tablas/t2.tex` desde el notebook.
  - **Verificación:** −0,9 / +14,9 / +30,7 / +29,9 / −4,3 µm.

- [x] **A2.2** · p. 35 · P1 · ✅
  - **Problema:** la estadística elemental (Tabla 3) debe cuadrar con la nueva Tabla 4.
  - **Cambio:** regenerar `PR/tablas/t7.tex` y conciliar `X̄ − VP` con `PC − VPC`.
  - **Verificación:** 33,33 vs 30,74 µm; diferencia térmica 2,59 µm.

- [ ] **A2.3** · p. 47 · P2 · 🔎
  - **Problema:** los pesos del balance (Tabla 8) dependen del redondeo de U.
  - **Cambio:** recalcular `PR/tablas/t6.tex` con cifras sin redondear.
  - **Verificación:** suma de pesos = 100,0 %.

- [x] **A2.4** · p. 48, 65 · P1 · ✅
  - **Problema:** cifras citadas a mano en prosa y conclusiones.
  - **Cambio:** actualizar `PR/p5-resultados.tex`, `inf/logros.tex` e `inf/conclusiones.tex`.
  - **Verificación:** ninguna cifra huérfana.

### A3. Conformidad

- [x] **A3.1** · p. 48 · P1 · ✅
  - **Problema:** la regla de decisión no está declarada formalmente.
  - **Cambio:** escribirla en `PR/p5-resultados.tex` (ILAC-G8 §4.2, banda de guarda w = U).
  - **Verificación:** misma regla en los tres capítulos.

- [x] **A3.2** · p. 48 · P1 · ✅
  - **Problema:** la decisión se apoya en cifras redondeadas (margen de 0,1 µm).
  - **Cambio:** calcular η sin redondear: η = 80 − 51,68 = 28,32 µm.

- [x] **A3.3** · p. 48 · P1 · ✅
  - **Problema:** Tabla 9 incoherente: 150 mm con `|E|−η = −0,1` etiquetado "zona de incertidumbre".
  - **Cambio:** repetir la tabla con los errores corregidos.
  - **Verificación:** 150 y 200 mm → zona de incertidumbre.

- [x] **A3.4** · p. 48 · P2 · ✅
  - **Problema:** uso de «sin riesgo» sin definir (aparece en p. 48).
  - **Cambio:** retirar la expresión o definirla con el nivel de riesgo.

- [x] **A3.5** · p. 48, 65 · P1 · ✅
  - **Problema:** el cierre afirma "el instrumento cumple".
  - **Cambio:** reescribir: no se puede declarar conformidad sin riesgo en 2 de 5 puntos (`PR/p5-resultados.tex`, `inf/conclusiones.tex`).

- [x] **A3.6** · p. 48, 65 · P2 · ✅
  - **Problema:** alcance no acotado (el EMPE se toma en 0–300 mm).
  - **Cambio:** acotar a exteriores 50–250 mm.

### A4. Contacto y repetibilidad

- [x] **A4.1** · p. 40 · P2 · ✅
  - **Problema:** el texto dice que la dispersión máxima está en 100 y 200 mm; la Tabla 5 tiene 100, 150 y 200.
  - **Cambio:** añadir 150 mm en `PR/p3-reduccion.tex` y revisar el desempate.

- [ ] **A4.2** · p. 40–42 · P1 · ✅
  - **Problema:** dos criterios: 200 mm (crítico) vs 250 mm (repeticiones).
  - **Cambio:** un solo criterio explícito en `p3-reduccion.tex` y `p4-componentes.tex`.

- [ ] **A4.3** · p. 34, 41 · P1 · ✅
  - **Problema:** 250,00 vs 250,08 mm atribuido a deriva sin evidencia.
  - **Cambio:** revisar hojas originales; si no se verifica, rotularlo como hipótesis.

- [ ] **A4.4** · p. 34, 41 · P2 · ✅
  - **Problema:** patrón y montaje de interiores/profundidad no identificados.
  - **Cambio:** documentarlos en `PR/p4-componentes.tex`, con método de contacto.

- [ ] **A4.5** · p. 34, 41 · P2 · ✅
  - **Problema:** ensayos geométricos (L, J, K) sin registro.
  - **Cambio:** vincular cada valor de `PR/tablas/t5.tex` a su medición.

### A5. Modelo de incertidumbre

- [x] **A5.1** · p. 40–47 · P1 · ✅
  - **Problema:** mensurando ambiguo: media de 3 posiciones vs lectura individual.
  - **Cambio:** declararlo y ajustar el presupuesto (el contacto no se suma dos veces).

- [x] **A5.2** · p. 43 · P1 · ✅
  - **Problema:** ec. (115) fija `a = r/2` con `r = d/m`, `m = 2`; la sustitución (116) usa `(0.05/2)/√3` = 14,43 µm, que corresponde a `a = r`, no a `r/2` (con `a = 0,0125` serían 7,22 µm).
  - **Cambio:** elegir y justificar en `PR/p4-componentes.tex`: u = 14,43 (m = 1) o u = 7,22 (subdivisión visual).
  - **Verificación:** coherente con "múltiplos de 0,05 mm" de `p1-datos.tex`.

- [x] **A5.3** · p. 40 · P2 · ✅
  - **Problema:** semiamplitud del contacto `a = E/2` sin justificar.
  - **Cambio:** justificarla con PC-012 o cambiar de modelo.

- [ ] **A5.4** · p. 44–46 · P2 · ✅
  - **Problema:** `u(L_BP)` se evalúa solo con la pila de 250 mm y se aplica a los 5 puntos.
  - **Cambio:** calcularlo por punto y discutir correlación y película de adherencia.

- [ ] **A5.5** · p. 47 · P1 · ✅
  - **Problema:** un único U = 51,68 µm global.
  - **Cambio:** reportar error + U por punto con k y alcance.

### A6. Patrones

- [ ] **A6.1** · p. 38–39 · P1 · ✅
  - **Problema:** `C_CERT_BLOQUE = 0` (sin desviaciones certificadas).
  - **Cambio:** incorporar las desviaciones reales en la celda `VPC` del notebook.

- [ ] **A6.2** · p. 38–39 · P1 · ✅
  - **Problema:** la hipótesis c_cert = 0 no se declara como limitación.
  - **Cambio:** declararla con su efecto sobre E en `PR/p3-reduccion.tex`.

- [ ] **A6.3** · p. 68–71 · P2 · ✅
  - **Problema:** no hay extracto de certificado del patrón.
  - **Cambio:** añadir patrón, fecha, valor, U y k en `inf/anexos.tex`.

---

## B. Comparador Mitutoyo ID-S1012M

### B1. Repetibilidad y cuantización

- [ ] **B1.1** · p. 49–56 · P1 · ✅
  - **Problema:** `u(δl_res) = 0,577 µm` por subdivisión visual (m = 5) de una pantalla digital.
  - **Cambio:** sustituir por 0,01/√12 = **2,89 µm** en `RC/mod.tex`, salvo evidencia de lectura a 0,002 mm.

- [ ] **B1.2** · p. 51 · P1 · ✅
  - **Problema:** `s/√5 = 3,16 µm` (de 7 mm) aplicado a puntos con una sola lectura.
  - **Cambio:** justificar con registros o separar el tratamiento (`RC/mod.tex`, `RC/tablas/t6.tex`).

- [ ] **B1.3** · p. 49–56 · P2 · ✅
  - **Problema:** posible solapamiento repetibilidad/cuantización.
  - **Cambio:** declarar si la cuantización ya está contenida en s.

- [ ] **B1.4** · p. 56–57 · P2 · 🔎
  - **Problema:** balance con pesos obsoletos.
  - **Cambio:** regenerar `RC/tablas/t3.tex`, `t5.tex` y `t6.tex`.
  - **Verificación:** la resolución pasaría de 2,6 % a ≈40 %; suma = 100 %.

### B2. Conformidad

- [ ] **B2.1** · p. 49, 56, 65 · P1 · ✅
  - **Problema:** **no existe sección de conformidad** en el capítulo (4.2.1–4.2.8 no la incluyen).
  - **Cambio:** añadir sección con regla, EMPE y resultado por punto en `RC/mod.tex`.

- [ ] **B2.2** · p. 49, 56, 65 · P1 · ✅
  - **Problema:** EMPE ±20 µm sin ficha del código exacto.
  - **Cambio:** incorporar la ficha Mitutoyo ID-S1012M.

- [ ] **B2.3** · p. 65 · P1 · ✅
  - **Problema:** "no cumple" sin sustento: con U = 7,11 → η = 12,89 µm y `|E|` = 20 cae en zona de incertidumbre.
  - **Cambio:** corregir el ítem 2 de `inf/conclusiones.tex`.

- [ ] **B2.4** · p. 49–56 · P2 · ✅
  - **Problema:** se confunden error de indicación y recorrido de errores (`f_e = 20 µm`).
  - **Cambio:** distinguir ambos conceptos y sus usos.

- [ ] **B2.5** · p. 49–56 · P2 · ✅
  - **Problema:** solo serie de ascenso; sin descendente ni histéresis.
  - **Cambio:** añadir el ensayo o declarar que no se evaluó.

### B3. Coherencia

- [ ] **B3.1** · p. 38–39, 49–56 · P2 · 🔎
  - **Problema:** convención térmica distinta entre capítulos (aquí una corrección, en el pie de rey dos).
  - **Cambio:** alinear los tres capítulos con la misma forma funcional.

- [ ] **B3.2** · p. 49–56 · P3 · 🔎
  - **Problema:** redondeos dispares en tablas (7,0100 mm frente a 3 decimales).
  - **Cambio:** unificar criterio de cifras.

---

## C. Medidor ultrasónico INSIZE ISU-100D

### C1. Patrón y presupuesto

- [ ] **C1.1** · p. 62 · P2 · ❌
  - **Problema (falso):** el revisor afirma que la ec. (189) muestra «0,12 mm». No existe: el `.tex` dice `0.1^2/3` y la capa de texto del PDF pega `0.1` con el exponente `2`. El valor real es 0,10 mm, coherente con la prosa.
  - **Sin objeto:** el recálculo de 73,65 µm y el «rehacer las Tablas 18 y 19».
  - **Lo que sí queda:** el informe **no cita el origen documental de la deriva 0,10 mm**.
  - **Cambio:** citar la fuente (ficha del patrón escalonado) o declararla como hipótesis.

- [ ] **C1.2** · p. 62 · P1 · ✅
  - **Problema:** el 93,3 % se atribuye a la deriva.
  - **Cambio:** atribuirlo al patrón completo (certificado + deriva); la deriva sola es ≈78,6 % (`UT/mod.tex`, `UT/tablas/t4.tex`).

- [ ] **C1.3** · p. 62 · P3 · 🔎
  - **Problema:** «casi siete veces mayor que la repetibilidad» es ambiguo, no erróneo: frente a la repetibilidad típica (media 10,0 µm) son 6,3×; frente al punto peor (16,55 µm), 3,8×.
  - **Cambio:** precisar el referente («frente a la repetibilidad típica de ~10 µm»).

- [ ] **C1.4** · p. 63 · P2 · 🔎
  - **Problema:** las tablas de componentes y balance dependen de la cita del origen de la deriva.
  - **Cambio:** si se corrige la deriva, regenerar `UT/tablas/t3.tex` y `t4.tex`.

### C2. Método y especificación

- [ ] **C2.1** · p. 29, 59–60 · P1 · ✅
  - **Problema:** sin registro de ajuste de cero/velocidad, sonda, acoplante, T y velocidad configurada.
  - **Cambio:** añadir tabla de condiciones del ensayo en `UT/mod.tex`.

- [ ] **C2.2** · p. 59–60 · P2 · ✅
  - **Problema:** no se indica si el mismo bloque sirvió para ajuste y verificación.
  - **Cambio:** declararlo.

- [ ] **C2.3** · p. 29–30, 59–63 · P2 · ⚠️
  - **Problema:** `u(δc_L)` aparece en el capítulo de END y desaparece del presupuesto.
  - **Cambio:** justificar su exclusión o incorporarlo.
  - **Ojo:** el revisor cita la ec. (75); es la **(72)** (velocidad); (75) es `u_c²(d)` de PC-029.

- [ ] **C2.4** · p. 59–63 · P1 · ✅
  - **Problema:** no hay error corregido ni U por punto con espesores certificados.
  - **Cambio:** añadir la corrección por certificado y la tabla por punto.

- [ ] **C2.5** · p. 63 · P1 · ✅
  - **Problema:** no se contrasta con la especificación INSIZE (±50 µm; ±(50+H) µm).
  - **Cambio:** añadir el contraste y explicar que con w = U la banda de aceptación queda vacía.

- [ ] **C2.6** · p. 63, 65 · P1 · ✅
  - **Problema:** se afirma que el equipo carece de EMPE (conclusiones, ítem 5).
  - **Cambio:** reescribir: la ficha existe; lo que falta es capacidad de decisión (`UT/mod.tex`, `inf/conclusiones.tex`).

- [ ] **C2.7** · p. 59–60 · P3 · 🔎
  - **Problema:** intervalo ensayado (2,5–25 mm) frente a los rangos de la ficha, sin explicar.
  - **Cambio:** explicar el desajuste.

---

## D. Ensayos no destructivos y radiación óptica

### D1. Evidencia

- [ ] **D1.1** · p. 24–31 · P1 · ✅
  - **Problema:** no se distingue actividad ejecutada / observada / estudiada.
  - **Cambio:** rotular cada método (PT, MT, UT, VT) en `inf/c1p5-end.tex`.

- [ ] **D1.2** · p. 24–31, 64 · P1 · ✅
  - **Problema:** sin ficha o registro de los ensayos ejecutados.
  - **Cambio:** añadir ficha (fecha, pieza, equipo, condiciones, indicaciones, criterio, participación) en `inf/c1p5-end.tex` e `inf/anexos.tex`.

- [ ] **D1.3** · p. 24–31, 64 · P2 · ✅
  - **Problema:** fotografías de anexos sin vínculo a registros ni a los logros.
  - **Cambio:** enlazar cada figura con su registro (`inf/anexos.tex`, `inf/logros.tex`).

- [ ] **D1.4** · p. 68 · P1 · 🔎
  - **Problema:** `\todo{Incorporar los certificados…}` **se imprime** en el PDF compilado (p. 68).
  - **Cambio:** resolverlo o eliminarlo de `inf/anexos.tex`.

### D2. UV-A y aseguramiento de la calidad

- [ ] **D2.1** · p. 23, 26, 67–68 · P1 · ✅
  - **Problema:** lámpara y radiómetro sin identificar; sensor sin calibración documentada.
  - **Cambio:** marca, modelo, serie y certificado del sensor.

- [ ] **D2.2** · p. 23, 26, 67–68 · P1 · ✅
  - **Problema:** sin valores medidos de irradiancia UV-A ni de iluminancia ambiental.
  - **Cambio:** registrar las lecturas del ensayo (requisito ≥1000 µW/cm²).

- [ ] **D2.3** · p. 23, 26 · P2 · ✅
  - **Problema:** no se aclara si los 38 cm corresponden a la comprobación de la lámpara o al ensayo.
  - **Cambio:** separar comprobación y geometría real.

- [ ] **D2.4** · p. 23, 26 · P1 · ✅
  - **Problema:** criterio de fluorescencia y de exposición ocupacional tratados como uno.
  - **Cambio:** separarlos (ICNIRP para ocular y cutánea).

- [ ] **D2.5** · p. 23, 26, 67–68 · P1 · ✅
  - **Problema:** sin tiempos, condiciones de exposición ni protección aplicada.
  - **Cambio:** registrar la práctica real (`inf/c1p5-end.tex`, `inf/logros.tex`).

- [ ] **D2.6** · p. 23, 26 · P2 · ✅
  - **Problema:** no se clasifica la naturaleza física de las radiaciones.
  - **Cambio:** UV-A 365 nm = radiación óptica no ionizante; US = onda mecánica.

### D3. Fundamento físico

- [ ] **D3.1** · p. 27 · P1 · ✅
  - **Problema:** fuerza Kelvin sin el factor 1/2 del dipolo inducido lineal (ec. 70).
  - **Cambio:** añadir 1/2 o justificar χ_m efectiva.

- [ ] **D3.2** · p. 29 · P2 · ✅
  - **Problema:** `e = c_L Δt/2` (ec. 73) sin declarar supuestos de incidencia y trayecto.
  - **Cambio:** explicitar incidencia normal y trayecto único.

- [ ] **D3.3** · p. 29 · P2 · ✅
  - **Problema:** no se dice cómo se compensan retardo de suela y trayecto oblicuo.
  - **Cambio:** documentar el método (¿sonda dual?) en `inf/c1p5-end.tex` y `UT/mod.tex`.

- [ ] **D3.4** · p. 31 · P3 · ✅
  - **Problema:** 70 µm presentados como capacidad real de inspección visual.
  - **Cambio:** presentarlos como estimación ideal dependiente de contraste, luz y geometría.

---

## E. Evidencia académica y trazabilidad

- [ ] **E1** · p. 1, 64–65 · P1 · ✅
  - **Problema:** 300 h declaradas frente al mínimo de 280 h del plan §6.2.7, sin constancia.
  - **Cambio:** adjuntar constancia, registro de actividades y validación de supervisión (`inf/portada.tex`, `inf/logros.tex`).
  - **Ojo:** el mínimo de 280 h es dato externo, no verificable en el repo.

- [ ] **E2** · p. 1 · P3 · 🔎
  - **Problema:** nombre del centro inconsistente ("PHYSICS TECHNOLOGY INVESTIGATION (PHYTECHIN EIRL)" vs "PHYTECHIN EIRL").
  - **Cambio:** unificar con el oficio.

- [ ] **E3** · p. 68–71 · P1 · ✅
  - **Problema:** faltan hojas de datos y extractos de certificados de los cuatro patrones.
  - **Cambio:** adjuntarlos (patrón, fecha, valor, U, k) en `inf/anexos.tex`.

- [ ] **E4** · p. 68–71 · P2 · ✅
  - **Problema:** no se indica edición, apartados aplicados ni desviaciones de PC-012/014/029.
  - **Cambio:** añadir nota de aplicación y desviaciones por instrumento.

- [ ] **E5** · p. 68–71 · P2 · ✅
  - **Problema:** no se declara que todas las cifras provienen de un mismo cálculo.
  - **Cambio:** declararlo y citar los notebooks.

- [ ] **E6** · p. 68–71 · P3 · 🔎
  - **Problema:** marco estadístico extenso no vinculado a los modelos usados (observación genérica).
  - **Cambio:** concentrarlo en lo efectivamente aplicado (`c1p4-errors.tex`, `c1p5-*.tex`).

---

## F. Transversal

- [ ] **F1** · p. 33–63 · P2 · ✅
  - **Problema:** unidades y redondeos heterogéneos entre tablas y ejes.
  - **Cambio:** unificar cifras significativas y etiquetas.

- [ ] **F2** · p. 65 · P1 · 🔎
  - **Problema:** `conclusiones.tex`, ítems 2 y 5, insostenibles tras las correcciones.
  - **Cambio:** reescribir los ítems afectados.

- [ ] **F3** · p. 64 · P2 · 🔎
  - **Problema:** `logros.tex` declara actividades sin respaldo documental.
  - **Cambio:** ajustarlo a lo que tenga registro.

- [ ] **F4** · p. 68 · P1 · 🔎
  - **Problema:** `\todo{}` y comentarios de trabajo impresos en `inf/`.
  - **Cambio:** búsqueda y limpieza final.
  - **Verificación:** `grep todo` vacío.

- [ ] **F5** · — · P1 · 🔎
  - **Problema:** el PDF no se compila en `inf/build/` en esta máquina.
  - **Cambio:** `cd inf && latexmk main.tex`.
  - **Verificación:** compila sin errores ni referencias rotas (ya verificado en copia temporal: 72 pp).

- [ ] **F6** · p. 33–63, 68–71 · P1 · 🔎
  - **Problema:** riesgo de cifras desincronizadas texto ↔ tabla ↔ notebook.
  - **Cambio:** verificación cruzada final.
  - **Verificación:** cero discrepancias.

- [ ] **F7** · — · P3 · 🔎
  - **Problema:** `Overfull \hbox` en la tabla de nomenclatura del pie de rey: la entrada «Error por cambio de la escala de exteriores a interiores» desborda y parte la palabra (`PR/p1-datos.tex`).
  - **Cambio:** acortar la etiqueta o usar columna `p{}` con `\raggedright`.
  - **Verificación:** `grep Overfull build/main.log` sin coincidencias en esa tabla.

- [ ] **F8** · — · P3 · 🔎
  - **Problema:** MiKTeX avisa en cada pasada de que no se ha comprobado si hay actualizaciones.
  - **Cambio:** `mpm --update-db` una vez.
  - **Verificación:** el aviso desaparece; no afecta al PDF (72 pp, exit 0).

---

## Decisiones bloqueantes (marcar antes de editar)

- [ ] **D-1 · Certificados de bloques patrón** → A6.1, A6.2, E3. Sin ellos, `c_cert = 0` declarado como limitación.
- [ ] **D-2 · Convención térmica** (20 °C vs. temperatura de ensayo) → A1.4, B3.1.
- [ ] **D-3 · Regla de decisión** (ILAC-G8 con banda de guarda vs. aceptación simple) → A3.1, B2.1.
- [ ] **D-4 · Punto de repetibilidad** del pie de rey (justificar 250 mm o asumir que no hay repeticiones en el punto crítico) → A4.2.
- [ ] **D-5 · Ficha exacta del comparador** (código, EMPE) → B2.2.
- [ ] **D-6 · Ficha del patrón escalonado** (certificado y deriva real) → C1.1, C1.4.

## Orden de ejecución

1. A1 → A2 (el modelo y sus tablas son la raíz de todo lo numérico del capítulo 4).
2. A3 (decisión de conformidad con cifras ya corregidas).
3. A4, A5 (repetición, mensurando y notación).
4. B1 → B2, C1 → C2 (mismo esquema en los otros dos instrumentos).
5. D1 → D2 → D3 (evidencia y seguridad).
6. E y F (trazabilidad, conclusiones y compilación).
