# Cómo digo que Newton funciona

Notas de revisión. No es parte de la tesis, bórralo cuando ya no sirva.
Estado del repo: 2026-11-02, sin commits nuevos desde `aa952d3`.

---

## 1. El problema, en una frase

Hay **tres afirmaciones distintas** sobre convergencia en la tesis, y el conflicto
siempre fue que suenan a la misma cosa y no lo son. Mientras estén mezcladas, cualquier
redacción se siente o bien falsa o bien evasiva.

| # | Afirmación | ¿Probada? | ¿Dónde vive? |
|---|---|---|---|
| A | Newton converge Q-cuadráticamente a la raíz de $N$, **localmente y con $\tau$ fijo** | **Sí**, completa | `apendices.tex:6-62` |
| B | Un solo paso de Newton por iteración, con $\tau$ cambiando, hace progreso | No en tu código | `main.tex:526` (azul) |
| C | El método converge al óptimo desde cualquier punto inicial | No, y no la hagas | ningún sitio todavía |

El error de fondo era tratar A como si fuera la justificación de C. No lo es. A y C no
se tocan.

---

## 2. Qué es cada una

### A. Newton local, $\tau$ fijo

Esto es lo que demuestra tu apéndice, y está **bien hecho**. Verificas las tres hipótesis
del Teorema 11.2 de Nocedal:

1. $N \in \mathcal{C}^\infty$, porque toda componente es un polinomio (grado 1 en los tres
   primeros bloques, grado 2 en $\mu_j z_j - \tau$).
2. La raíz es no degenerada: $J_N$ no singular donde $\mu, z > 0$ (Lema `lem:JN_nonsingular`),
   y la raíz del sistema perturbado cumple $\mu_j^* z_j^* = \tau > 0$, así que ninguna
   componente se anula.
3. $J_N$ es Lipschitz en todo $\mathbb{R}^s$ (Lema `lem:JN_lipschitz`).

Conclusión: Q-cuadrática, si arrancas suficientemente cerca. **Correcto y citable.**

Lo único que hay que decir junto a ella, y que ya está en `main.tex:525`, es que es
**local** y es **para un $\tau$ fijo**. Sin esas dos palabras la frase promete lo que no
cumple.

### B. Un paso, $\tau$ moviéndose

Aquí estaba el nudo real. Tu código **nunca itera Newton hasta converger**. Da un paso y
cambia $\tau$. Entonces A no aplica literalmente, porque la raíz a la que Newton
convergería ya no es la misma en la iteración siguiente.

La salida no es apelar a Newton. Es cambiar la cantidad que mides:

- Las **tres primeras componentes** de $N$ son lineales. El paso de Newton las anula de
  forma **exacta**. Todo el error de linealización vive en la fila de complementariedad,
  donde $R_2$ tiene entradas $\delta_{\mu_j}\delta_{z_j}$.
- Por tanto un paso no es "resolver mal cuatro ecuaciones". Es resolver **exactamente
  tres** y linealizar **una**.
- Lo único que falta por anular es $M_c = \frac{\mu^T z}{p}$. El progreso del método es
  que $M_c$ baje, no que Newton converja.

Y la infactibilidad del punto inicial se resuelve con lo mismo: si $r = (r_x, r_\lambda, r_\mu)$,
entonces
$$r^{+} = (1-\alpha)\, r$$
exacto, porque usas **un solo $\alpha$** para todos los bloques. La infactibilidad se
contrae igual que el paso y se anula en el límite junto con $M_c$.

Esto es lo que dice el párrafo azul de `main.tex:526`. **Revísalo y decide si se queda.**

### C. Convergencia global

Lo que sí existe y sí está probado, pero **no para tu código**:

Nocedal §14.1 define el entorno
$$\mathcal{N}_{-\infty}(\gamma) = \{(x,\lambda,z) \in \mathcal{F}^o : \mu_i z_i \geq \gamma M_c \ \forall i\}$$
(ecuación 14.18, p. 399). El Algoritmo 14.2 elige $\alpha$ como el paso **más largo que
mantiene el iterado dentro de ese entorno**. Bajo esa hipótesis, el Teorema 14.3 (p. 402)
da
$$M_c^{k+1} \leq \left(1 - \frac{\delta}{n}\right) M_c^{k}$$
y el Teorema 14.4 (p. 406) lo convierte en $O(n \log \frac{1}{\epsilon})$ iteraciones.

**Tu código no hace eso.** `paso_intpoint` (IPM_functions.py:79-87) es fracción a la
frontera con $\varepsilon = 0.01$: solo garantiza $\mu, z > 0$, nunca comprueba
$\mu_i z_i \geq \gamma M_c$. Así que la hipótesis del Teorema 14.3 no está impuesta y el
teorema no te cubre.

Nocedal dice esto literalmente, p. 409:

> *"Practical implementations typically do not enforce membership of the central path
> neighborhoods $\mathcal{N}_2$ and $\mathcal{N}_{-\infty}$"*

y a continuación describe exactamente tu regla de paso (ecuación 14.36, razón más
retroceso).

---

## 3. Los dos "entornos" no son el mismo objeto

Esto es lo que más confusión creó, porque Nocedal usa la palabra *neighborhood* para
ambos sin avisar:

| | $\mathcal{N}_{-\infty}(\gamma)$ | la bola de Newton |
|---|---|---|
| centro | **toda** la trayectoria central | **un** punto $u^*(\tau_k)$ |
| tamaño | enorme, con $\gamma \approx 10^{-3}$ es casi todo $\mathcal{F}^o$ | pequeña, radio desconocido |
| para qué | que $M_c$ decrezca (Thm 14.3) | convergencia Q-cuadrática |
| dónde está | afirmación C | afirmación A, tu apéndice |

Si en el texto escribes "en una vecindad" sin decir de qué, el lector mezcla las dos.

---

## 4. Citas verificadas contra `NumericalOptimization.pdf`

Todas comprobadas, no de memoria:

| Para | Cita | Página del libro |
|---|---|---|
| Teorema de Newton local | Teorema 11.2 | §11.1 |
| Definición de $\mathcal{N}_{-\infty}(\gamma)$ | ec. (14.18) | 399 |
| Algoritmo de seguimiento de paso largo | Alg. 14.2 | 400 |
| Decrecimiento de $M_c$ | Teorema 14.3, ec. (14.25) | 402 |
| Complejidad $O(n\log 1/\epsilon)$ | Teorema 14.4 | 406 |
| Arranque infactible es lo normal | §14.2 | 407 |
| No se impone el entorno; regla de paso | §14.2, ec. (14.36) | 409 |
| $r^{k+1} = (1-\alpha) r^k$ | ec. (14.37) | 409 |
| En QP el paso **igual** primal/dual | §16.6 | 483 |
| Alg. QP arranca solo con $(y^0,\lambda^0) > 0$ | Alg. 16.4 | 484 |
| Complejidad polinomial para QP convexa | Notas, remite a Nesterov–Nemirovskii | 492 |
| IPM para QP convexa, más detalle | Notas, remite a Wright [316] y Vanderbei [293] | 492 |
| **Los teoremas del Cap. 14 se conservan en QP convexa** | **§14.3, Extensions** | **415** |
| Existencia de la trayectoria central | Notas, remite a Fiacco & McCormick [98] | 417 |

Referencias completas, de la bibliografía de Nocedal:

- **[226]** Nesterov & Nemirovskii, *Interior Point Polynomial Methods in Convex
  Programming*, SIAM, Philadelphia, 1994.
- **[316]** S. J. Wright, *Primal-Dual Interior-Point Methods*, SIAM, Philadelphia, 1997.
- **[293]** Vanderbei, *Linear Programming: Foundations and Extensions*, 2ª ed., Springer, 2001.

**Esto resuelve el `CITE FROM WRIGHT'S BOOK` de `main.tex:348`.**

### ¿Está escrito en algún sitio *por qué* funciona?

Sí. Nocedal §14.3, p. 415, "Extensions":

> *"There are simple extensions of the algorithm to the monotone linear complementarity
> problem (LCP) and convex quadratic programming problems **for which the convergence and
> polynomial complexity properties of the linear programming algorithms are retained**."*

Es decir: los Teoremas 14.3 y 14.4 **se conservan** en QP convexa. No es analogía ni
esperanza, lo dice el libro que ya citas, y en la misma página escribe las condiciones
del LCP monótono (14.47) y señala que son las KKT disfrazadas. Tus condiciones KKT con
$Q \succ 0$ son una instancia de ese LCP.

Así que la respuesta a *"¿por qué demonios funciona?"* es, en orden:

1. **El mecanismo**: lo único que falta por anular es $M_c$, y el paso de Newton con
   centrado la contrae. Eso es el Teorema 14.3.
2. **Para QP convexa**: ese resultado se conserva (p. 415), vía LCP monótono.
3. **Para tu código concretamente**: no, porque no impones el entorno. Pero esa brecha
   entre teoría y práctica **también está documentada**, p. 409: los códigos prácticos no
   imponen el entorno y aun así funcionan.

Los puntos 1 y 2 son teoremas. El 3 es una observación empírica reconocida en la
literatura, no un agujero que tú hayas dejado.

### El punto importante sobre LP vs QP

Te preocupaba que todo viniera del Capítulo 14, que es programación lineal. **Ya no hace
falta.** El Algoritmo 16.4 (p. 484) es QP, y arranca con:

> *"Compute $(x^0, y^0, \lambda^0)$ with $(y^0, \lambda^0) > 0$"*

Positividad y nada más. Sin factibilidad. Es el precedente directo para tu punto inicial,
en el capítulo correcto.

Y de regalo, p. 483: en LP conviene separar $\alpha^{pri}$ y $\alpha^{dual}$ por la
ecuación (14.37), pero *"the situation is different in quadratic programming"*, y el
Algoritmo 16.4 se enuncia con **paso igual en primal y dual**. Que es justo lo que hace tu
código. Ahora mismo eso está sin explicar en la tesis.

---

## 5. Auditoría: dónde digo que converge

Todas las apariciones de "converge" y similares en `main.tex`, con veredicto.

| línea | qué dice | veredicto |
|---|---|---|
| 80 | *"se degenera conforme el algoritmo converge"* | **OK.** Descripción del fenómeno conocido, no una afirmación tuya. |
| 94 | *"La eliminación no degrada la convergencia... converge a la misma tasa por iteración"* | **OK pero pendiente.** Está dentro de *"Los resultados experimentales muestran que"*, así que está enmarcado como experimento, no como teorema. Correcto. Solo tiene que ser verdad cuando tengas los resultados, y ya hay un `CONFIRM THIS` al lado. |
| 341 | *"generan secuencias de iterados que convergen gradualmente hacia la solución óptima"* | **Flojo.** Es la afirmación C dicha a secas. Describe la clase de métodos en general y lleva cita cerca, así que pasa, pero es donde el lector se forma la idea de que todo esto está probado. |
| 347 | *"a medida que $\tau \to 0$, la trayectoria converge a un punto que satisface las KKT"* | **OK y es lo correcto.** Habla de la **trayectoria**, no de tus iterados. Eso sí está probado. La distinción trayectoria/iterados es justo la que salva el párrafo. |
| 348 | `CITE FROM WRIGHT'S BOOK` | **Arreglable ya.** Fiacco & McCormick [98] para existencia de la trayectoria (Notas p. 417); Nesterov–Nemirovskii y Wright [316] para QP. |
| 359 | *"exigiría resolver ese sistema hasta convergencia"* | **OK.** Es descriptivo y además dice que **no** lo haces. |
| 525 | *"La convergencia de este procedimiento queda garantizada por el Teorema 11.2"* | **El problema está aquí.** Ver abajo. |
| 527 | párrafo azul | **OK.** Acota explícitamente a local y $\tau$ fijo. |
| 756 | *"el proceso iterativo que reduce $\tau$ hasta alcanzar la convergencia"* | **Menor.** Da por hecho que se alcanza. En un pseudocódigo es aceptable. |
| 1561 | sobre la literatura | **OK.** |

### Lo que hay que corregir en la línea 525

Dos cosas, una grave y una de vocabulario.

**(a) El orden de la frase sobreafirma.** Empieza con *"La convergencia de este
procedimiento queda garantizada"* y el matiz (*"si el punto inicial es suficientemente
cercano"*) llega tres líneas después. Además *"este procedimiento"* es ambiguo: el
párrafo anterior acaba de decir que el paso **se itera**, así que el lector entiende
"el método converge", que es la afirmación C. Hay que poner la condición delante, no
detrás, y decir **a qué** converge: a la raíz de $N$ para ese $\tau$, no al óptimo.

**(b) Error de vocabulario.** Dice *"en todo iterado estrictamente factible
($\mu > \mathbf{0}_p$, $z > \mathbf{0}_p$)"*. Eso **no** es factibilidad estricta.
Factibilidad estricta es cumplir también $Ax = b$ y $Fx + z = d$, que es precisamente lo
que tus iterados **no** cumplen. Lo que quieres decir es *positividad estricta de
$\mu$ y $z$*. Tal como está, la frase contradice al párrafo azul que viene justo debajo,
que dice que el punto inicial no es factible.

---

## 6. Qué queda por hacer

### Pendiente

1. **Declarar los dos lemas del apéndice.** `apendices.tex` demuestra
   `lem:JN_nonsingular` (línea 66) y `lem:JN_lipschitz` (línea 105), pero **ninguno de
   los dos está enunciado en ninguna parte de la tesis**. Hay que enunciarlos en
   `main.tex`, donde se usan por primera vez (alrededor de la línea 526). Al hacerlo
   toman número del `\newtheorem{lemma}[theorem]{Lema}` que ya tienes en el preámbulo, y
   entonces la cita pasa de "véase el apéndice" (que no dice nada) a "véase el
   Lema~2.3", que es una cita de verdad.
   Además arregla `apendices.tex:48` y `:56`, que referencian esos mismos lemas
   inexistentes y van a imprimir `Lema ??` en cuanto descomentes el apéndice.
2. **Decidir si mencionas C.** Puedes **afirmarla** para QP convexa citando p. 415, y
   después decir en DISCUSIÓN que tu implementación no impone el entorno, igual que los
   códigos prácticos (p. 409). Pasa de ser un agujero a ser un párrafo con dos citas.
3. **`main.tex:348`**: sustituir `CITE FROM WRIGHT'S BOOK` por Fiacco & McCormick [98]
   (existencia de la trayectoria) y Nesterov–Nemirovskii / Wright [316] (QP).
4. **`main.tex:341`**: considerar añadir "bajo hipótesis apropiadas" o similar, para que
   no se lea como promesa.
5. **`main.tex:1582`**: `%\input{apendices}` está comentado. Todo el apéndice está fuera
   del PDF ahora mismo, incluida la demostración A.
6. **Opcional, barato, y mejora mucho los resultados**: registrar
   $\gamma^k = \frac{\min_i \mu^k_i z^k_i}{M_c^k}$ por iteración. Si se mantiene lejos de
   cero, puedes decir que la hipótesis del Teorema 14.3 se cumplió en todas las corridas.
   Pasas de "funciona, créeme" a "la hipótesis se cumplió, aquí está la gráfica". Una
   columna más en el dataframe.
7. **Opcional**: la identidad
   $M_c^{+} = (1 - \alpha(1-\sigma))\,M_c + \frac{\alpha^2}{p}\,\delta_x^T Q \delta_x$,
   que sale en cuatro líneas de tus propias ecuaciones. Explica de dónde viene el
   progreso, por qué el paso no puede alargarse sin más en QP (el término de segundo
   orden es **positivo**, al contrario que en PL, donde se anula) y por qué tiene sentido
   tu regla adaptativa de $\sigma$.

8. **`main.tex:1503`, `CITE THIS`**: el Lema~\ref{lem:espectral} (enunciado en
   `main.tex:1491`) no tiene fuente. Sus dos partes son resultados clásicos:
   (i) para una matriz simétrica, $\sigma_i = |\lambda_i|$; (ii)
   $\frac{1}{\kappa_2(A)}$ es la distancia relativa a la matriz singular más cercana.
   Hay que localizarlas en Trefethen--Bau o en Golub--Van Loan (ambos PDF están en el
   repo) y citar teorema y página; **no inventar el número**.
   De paso, la frase dice "La demostración de lo anterior", sin nombrar el Lema; conviene
   "La demostración del Lema~\ref{lem:espectral}".

9. **La frase de Montiel "en ausencia de errores de redondeo".** Localizada:
   `Tesis_Precondicionadores.pdf`, p.~31, §2.4 *Convergencia de MINRES*:

   > "En ausencia de errores de redondeo, el método de MINRES converge en a lo más $m$
   > pasos: $\|r_m\|_2 = 0$."

   Es la propiedad de terminación finita de los métodos de Krylov. Montiel añade justo
   después que "el resultado anterior es poco práctico". Dos razones por las que el
   asesor pudo objetarla:

   1. **No es "poco práctica", es falsa en punto flotante.** La terminación finita se
      destruye por la pérdida de ortogonalidad en la recurrencia de Lanczos. Montiel la
      presenta como un teorema verdadero pero inútil; en realidad la hipótesis nunca se
      cumple y la conclusión no sobrevive. Decir "poco práctico" lo suaviza de más.
   2. **Invita a confundir condicionamiento con redondeo**, que es grave en una tesis
      sobre precondicionadores. La dependencia de $\kappa$ en la *velocidad* de
      convergencia de MINRES vale también en aritmética exacta (es la cota polinomial
      minimax que él mismo escribe en el párrafo siguiente). Quitar el redondeo no quita
      el daño del condicionamiento.

   Refuerza la lectura (2): en la p.~34 escribe "sistemas mal condicionados son más
   sensibles a errores de redondeo", que enmarca el condicionamiento como un fenómeno de
   redondeo. El condicionamiento amplifica *cualquier* perturbación de los datos; el
   redondeo es sólo una de ellas.

   **Revisar que nuestra propia redacción no cometa el mismo desliz.**

### Hecho el 2026-11-02

- `main.tex:526` reescrito: "estrictamente factible" corregido a positividad, los dos
  `CITAR APENDICE` resueltos, colores y marcas `[ANTERIOR]`/`[NUEVA]` eliminados.
- Añadido el párrafo que justifica el blanco móvil (Alg.~14.2, Teorema~14.3, §14.3).
- Añadido el párrafo de arranque infactible, con `\cite[Alg.~16.4]`.
- `apendices.tex`: añadidas las etiquetas `proof:JN_nonsingular` y
  `proof:JN_lipschitz`, y enunciados los dos lemas que antes sólo se demostraban.
- `apendices.tex`: añadida la nota "Los dos casos límite" tras la demostración de
  `lem:K_nonsingular`, que cubre $z_i = 0$ (sigue no singular si las filas de $A$ y
  $F_i$ son independientes) y $\mu_i = 0$ (singular). Resuelve el
  `ADD A SMALL NOTE TO THE APPENDIX` de `main.tex:1059`, que ya puede borrarse.

---

## 7. Notación: correcciones para la revisión final

Detectadas el 2026-11-10 al escribir el glosario (`main.tex:76-213`). El glosario ya está
puesto y compila; lo que sigue es lo que hay que arreglar **en el resto del documento**
para que coincida con él.

### 7.1 `\hat` vs `\widehat` → usar `\widehat` en todo — HECHO 2026-11-10

Estado actual: `\widehat{K}` 6 veces en la sección de eliminación de `main.tex`;
`\hat{K}` en `main.tex:228` (intro), `\hat{G}` en `main.tex:91`, y `\hat{}` 14 veces en
`metodologia.tex`.

Decisión: **`\widehat` siempre**, para $K$, $L$, $\delta$ y $G$. Razón: `\hat` dibuja un
acento de ancho fijo pensado para minúsculas, y sobre una mayúscula queda pequeño y
descentrado; `\widehat` se estira al ancho del símbolo. Además la sección de eliminación,
que es la parte técnica donde el símbolo aparece más, ya usa `\widehat`, así que es el
cambio más corto.

Sustituciones a hacer: `\hat{K}` → `\widehat{K}`, `\hat{L}` → `\widehat{L}`,
`\hat{\delta}` → `\widehat{\delta}`, `\hat{G}` → `\widehat{G}`.

### 7.2 Criterio 3: el código incluye $\alpha$ (añadido con el asesor)

Verificado en `run_ipm_refine.py:107-112` y `run_ipm_elim.py:154-155`:

```python
z_percentage_change = alpha * delta_z / z   # z sigue siendo z^(k-1)
...
z += alpha * delta_z                        # sólo aquí z pasa a ser z^(k)
```

Y esto no fue siempre así. El commit `b140579` del repo de código, *"after revision with
Andreas"* (5 de junio de 2026), es exactamente el que cambia `delta_z/z` por
`alpha*delta_z/z` en `IPM_functions.py`, `intpoint_probs.ipynb`,
`intpoint_probs_not_reduced.ipynb` e `intpoint_tryout.ipynb`. Las versiones sin $\alpha$
siguen en `old-codes/` (`m_wright.ipynb:514`, `intpoint_probs.ipynb:354`). Así que sí: la
métrica se miraba primero como $\frac{\delta_{z_i}}{z_i}$ y $\alpha$ se añadió en esa
revisión.

Es decir, el código calcula $\frac{\alpha\,\delta_{z_i}}{z_i^{(k-1)}}$, que es exactamente
$\frac{z_i^{(k)} - z_i^{(k-1)}}{z_i^{(k-1)}}$: el cambio relativo entre iterados
consecutivos, **con la longitud de paso dentro**. No es $\frac{\delta_{z_i}}{z_i}$.

Esto es lo que recoge `eq:cambio_porcentual_z` en el glosario. Lo que falta:
`metodologia.tex:240` y `metodologia.tex:265` escriben `$\Delta z_i / z_i$` con barra y sin
decir qué es $\Delta z_i$. Cambiar a `\frac{\Delta z_i}{z_i}` y remitir a
`\eqref{eq:cambio_porcentual_z}`.

### 7.3 Índice de las restricciones de desigualdad: $j$ al principio, $i$ después

El documento usa dos letras para lo mismo. Con $j$: `main.tex:282` (definición de
$\mathcal{A}(x)$), `285`, `345`, `361`, `371`, `376`, `379`, `383` (condición de
complementariedad del Teorema KKT), `448`, `450`, `454`. Con $i$: toda la sección de
condicionamiento y de eliminación, y `metodologia.tex` entera ($\mu_i \to 0$,
$\mu_i z_i$, $z_i^*$, $T_i^{(k)}$).

El corte está justo donde el documento deja de hablar del problema general y empieza a
hablar de la restricción concreta que se elimina.

Decisión: **$i$ para las restricciones de desigualdad en todo el documento**, porque es la
letra que usa la parte original de la tesis (criterios, eliminación, resultados) y es la
que ya está en el glosario. Consecuencia: en la sección KKT hay que cambiar el índice de
igualdades, que ahora es $i$ (`\sum_{i=1}^m \lambda_i h_i`), a otra letra. Opciones:

- $i$ para desigualdades, $l$ para igualdades. Mínimo cambio en la parte nueva.
- $i$ para desigualdades, $j$ para igualdades. Simplemente intercambiar las dos letras en
  la sección KKT; es un intercambio limpio pero toca más líneas.

Cuidado con `metodologia.tex:414`, donde $j$ aparece con otro sentido: $\pm e_j$ como
índice de **columna** de una fila de $F$ (es decir, de una variable, no de una
restricción). Ahí $j$ es correcto y debe quedarse, pero conviene decirlo explícitamente.

**Y hay un tercer $i$, que además produce un error de verdad.** El índice de los valores
propios también es $i$: $\lambda_i(K)$, en `main.tex:167`, `1630`, `1632`, `1662`, `1667`,
`1683`. En la mayoría de los sitios no pasa nada porque el índice de restricción no
aparece cerca, pero en \eqref{eq:lambda\_min\_mu} (`main.tex:1683`) los dos conviven en la
misma desigualdad:

$$\min_i |\lambda_i(K)| \;\le\; \mu_i\, c_i$$

El $i$ de la izquierda está **ligado** por el $\min$ y recorre los valores propios; el de
la derecha está **libre** y señala una restricción concreta. Tal como está escrito, la
desigualdad no significa lo que queremos: un índice ligado no puede reaparecer libre al
otro lado. Lo mismo ocurre en el display de $\kappa_2(K)$ cuatro líneas más abajo, donde
$\frac{\max_i |\lambda_i(K)|}{\min_i |\lambda_i(K)|} \ge \frac{\|K\|_2}{c_i}\cdot\frac{1}{\mu_i}$
mezcla las dos cosas igual.

Esto hay que arreglarlo con independencia de lo que se decida sobre $i$/$j$.

**HECHO 2026-11-10.** Aplicado el intercambio completo: 23 sustituciones en `main.tex` y 5
en `apendices.tex`. En `metodologia.tex`, además, el índice de la suma de la ventana de
estabilidad pasó de $j$ a $t$ (era un tercer uso de $j$, como contador de iteraciones) y
el $\pm e_j$ de la línea 414 se reescribió como "$\pm$ un vector canónico", que es lo que
el paréntesis de esa frase ya explicaba.

Quedan como $j$, correctamente, sólo los índices de entrada de matriz: $a_{ij}$ en
`main.tex:1457-1458` y $m_{ij}$ en `apendices.tex:123`.

**Propuesta de índices aplicada:**

| objeto | índice | cuántos |
|---|---|---|
| restricciones de desigualdad | $i$ | $p$ |
| restricciones de igualdad | $j$ | $m$ |
| valores propios y valores singulares | $l$ | según la matriz |
| columnas de $F$ (variables) | $j$ en `metodologia.tex:414` → cambiar a $k$ o dejarlo y aclararlo | $n$ |

Es decir: intercambiar $i \leftrightarrow j$ en el capítulo KKT (`main.tex:346`, `362`,
`372`, `377`, `380`, `383`, y las líneas de $\mu_j z_j$ en `448`-`454`), y pasar el índice
espectral a $l$.

### 7.4 Los épsilon: la grafía (HECHO 2026-11-10) y dos hallazgos nuevos

Son tres cantidades genuinamente distintas y está bien que haya tres símbolos:

| símbolo | qué es | valor |
|---|---|---|
| $\varepsilon$ | margen de separación de la frontera al calcular $\alpha$ | $0.01$ |
| $\varepsilon_{\text{tol}}$ | tolerancia de paro sobre $\|N\|_\infty$ | ver 7.5 |
| $\epsilon_{\text{maq}}$ | precisión de máquina | $2^{-53}$ |

El problema es otro: `\epsilon` y `\varepsilon` **no son el mismo glifo** ($\epsilon$ es
el lunado, $\varepsilon$ el abierto). El documento usa `\varepsilon` para los dos
primeros y `\epsilon` para el tercero, así que la precisión de máquina parece pertenecer a
otra familia de símbolos por un detalle tipográfico, no por su significado.

Arreglo aplicado: `\varepsilon` en los tres. Las 8 apariciones de
`\epsilon_{\text{maq}}` en `main.tex` pasaron a `\varepsilon_{\text{maq}}`.

Al hacerlo salieron dos cosas que no había visto:

**(a) `metodologia.tex:50` usaba un cuarto símbolo y otro valor.** Escribía
`\varepsilon_{\text{mach}}` (subíndice en inglés) con el valor $2.2 \times 10^{-16}$,
mientras `main.tex` define $\varepsilon_{\text{maq}} = 2^{-53} \approx 1.1 \times 10^{-16}$.
No es un redondeo distinto: son dos constantes, y la terminología de los libros no es
uniforme. Verificado en los PDF del repo:

| fuente | $2^{-53} \approx 1.1\times10^{-16}$ | $2^{-52} \approx 2.2\times10^{-16}$ |
|---|---|---|
| Trefethen & Bau, Lecture 13 | $\epsilon_{\text{machine}}$ | — |
| Golub & Van Loan 4ª, §2.7.3 ec. (2.7.5), p. 96 | *unit roundoff* $u$ | — |
| Golub & Van Loan 4ª, §2.7.2, p. 95 | — | *machine epsilon* |
| Nocedal & Wright 2ª, Ap. A, p. 614 | *unit roundoff* $u$ | — |
| `np.finfo(float).eps` | — | lo que devuelve |

Es decir: lo que la tesis llama $\varepsilon_{\text{maq}}$ y usa en
\eqref{eq:error_maquina} es la cota del error relativo de representación, y **el valor y el
nombre son los correctos bajo la convención de Trefethen**, que es justo el libro que la
tesis cita ahí. Lo que Golub llama "machine epsilon" es el doble. No había que cambiar
nada; sólo faltaba decirlo, porque la tesis cita a los dos libros.

No hace falta decir nada de esto en la tesis: la decisión fue dejar el texto como estaba.
La tabla queda aquí sólo como respaldo por si el asesor pregunta de dónde sale el
$2^{-53}$.

Las citas de Golub §2.7.2 y §2.7.3 y la de Nocedal Ap. A, p. 614 están verificadas contra
los PDF del repo. La de Trefethen Lecture 13, que es la que la tesis usa, **no se pudo
verificar**: `Trefethen-Bau.pdf` del repo es un escaneo sin texto extraíble. Conviene
comprobarla en papel.

Consecuencia para la nota al pie de `metodologia.tex:409`: el `EPS` del código es
`np.finfo(float).eps` $= 2^{-52} = 2\varepsilon_{\text{maq}}$, así que el umbral del código
es exactamente $2n\varepsilon_{\text{maq}}\sigma_{\max}(K)$. Escrito así, sin el "del orden
de" con el que lo había dejado.

**(b) Había un quinto uso de $\varepsilon$ a secas**, en la nota al pie de la tabla de
condicionamiento (`metodologia.tex:409`), con el sentido de umbral de singularidad
numérica. Chocaba con el margen de frontera $\varepsilon = 0.01$. Además la nota escribía
$\sigma_{\min}(K) < \varepsilon\,\sigma_{\max}(K)$, que oculta el factor de dimensión: el
código (`compare.py:199`, `validate_benchmark.py:146`) calcula
`sK[-1] < sK[0] * EPS * K.shape[0]`, es decir, con un factor $n$. Reescrito como
$\sigma_{\min}(K) < 2n\,\varepsilon_{\text{maq}}\,\sigma_{\max}(K)$, que es el umbral exacto.

Punto menor y opinable: $\varepsilon$ a secas y $\varepsilon_{\text{tol}}$ se distinguen
sólo por el subíndice, y aparecen en secciones vecinas. Si molesta, el margen de frontera
podría pasar a $\gamma$ o $\eta$. No es urgente.

### 7.5 La tolerancia: dos experimentos, pero `main.tex` daba el valor equivocado — HECHO 2026-11-10

Verificado en el código:

- `run_ipm_refine.py:31`, `run_ipm_elim.py:19`, `compare.py:25`: `tol=1e-7`, `kmax=100`.
  Son los que producen el benchmark de Maros-Meszaros (los 9 problemas).
- `intpoint_probs_not_reduced.ipynb`: `tol = 1e-6`, `kmax = 100`. Es el que produce la
  comparación NETLIB contra Montiel (afiro, blend, fit1d, fit1p, grow7/15/22, kb2).

Así que `metodologia.tex:490` ("Usamos la misma tolerancia, $\|\text{KKT}\|_\infty <
10^{-6}$") **es correcto**: es deliberado, para igualar la de Montiel. No hay nada que
corregir en el cuerpo del texto.

Pero al comprobarlo salió un error de verdad en el cuerpo del texto. `main.tex` decía
$\varepsilon_{\text{tol}} = 10^{-6}$ en la sección del pseudocódigo (dos veces, líneas 903
y 1005), que es el valor de la comparación con Montiel, no el de los experimentos propios.
Contradecía al código (`tol=1e-7`), al algoritmo de `metodologia.tex:300` y a las tablas de
resultados, donde DUAL4 converge a $1.0 \times 10^{-7}$. Corregido a $10^{-7}$ en ambas.

Además, la línea 903 era una **frase duplicada**: repetía palabra por palabra el comienzo de
la 904. Eliminada.

Queda por decidir (no tocado): el párrafo de parámetros aparece dos veces, una justo
**antes** del algoritmo (línea 903) y otra justo **después** (línea 1005, abierta con
"Cabe notar que"). El algoritmo ocupa las líneas 912-1003, partido en dos entornos
`algorithm` con `\algstore`/`\algrestore`, así que las dos copias enmarcan el
pseudocódigo. Son el mismo texto salvo "mantenerlo fijo" / "mantener $\sigma$ fija".
Recomendación: conservar la de antes (explica los parámetros que el lector va a ver en el
`\REQUIRE`) y borrar la de después.

El glosario ya nombra los dos valores y dice a qué experimento corresponde cada uno.

El resto del punto inicial sí coincide con el texto: `run_ipm_refine.py:37-40` pone
`x = ones`, `mu = ones`, `z = ones`, `lamda = zeros`, y `kmax = 100`.

### 7.6 Otros dos, menores

- `main.tex:463` y `main.tex:547` llaman $F(x,\lambda,\mu,z)$ al sistema KKT, pero $F$ es
  la matriz de las restricciones de desigualdad en todo el resto del documento. En
  `main.tex:564` conviven en la misma ecuación: $N := F - (\ldots)$. Renombrar el sistema
  (por ejemplo $\Phi$) y dejar $N$ para el perturbado.
- `main.tex:578-590` escribe la componente $i$ como superíndice, $\delta_v^{(i)}$, 7
  veces, mientras el resto del documento usa subíndice. Choca a la vista con el
  superíndice de iteración $(k)$. Pasar a $\delta_{v_i}$.
- `metodologia.tex:277` introduce $p'$ (restricciones que sobreviven) y usa $\mathcal{E}$
  sin definirlo; `main.tex` sólo trata el caso de un índice ($n+m+p-1$) y nunca nombra el
  conjunto eliminado. El glosario ya define $\mathcal{E}$ y apunta a
  `subsec:eliminacion_K`, donde todavía no aparece.

---

## 8. El archivo de metodología: deshecha la unión (2026-11-10)

`metodologia.tex` era una copia de
`thesis_int_point/benchmark/benchmark_tables.tex`, hecha para que `main.tex` pudiera
hacerle `\input` y producir un solo PDF (no se puede hacer `\input` a un archivo de otro
repositorio, y en Overleaf menos).

Las dos copias se separaron el mismo día: en `benchmark_tables.tex` se llenaron la tabla de
NETLIB con los 20 problemas, la tabla de comparación con Montiel y los cuatro párrafos de
análisis, mientras la copia sólo tenía marcadores `[RESULTADOS PENDIENTES]`. Las
correcciones de notación, en cambio, se habían aplicado sólo a la copia.

Decisión: deshacer la unión hasta que los resultados estén cerrados.
`\input{metodologia}` quedó comentado en `main.tex:1720` y `metodologia.tex` se borró del
repo. Sigue recuperable del commit `f8fce19`. `main.tex` vuelve a 39 páginas y compila sin
referencias indefinidas.

El único enlace que iba de `main.tex` a ese archivo era la referencia a
`tab:detection_criteria` en el glosario. Quedó como texto plano, con un comentario al lado
que dice qué restaurar al volver a unir.

### Al volver a unir: las correcciones de notación que hay que reaplicar

`benchmark_tables.tex` **no las tiene**. Desde `thesis_int_point/benchmark/`:

```sh
perl -pi -e 's/\\hat\{/\\widehat{/g' benchmark_tables.tex
perl -pi -e 's/\$\\varepsilon_\{\\text\{mach\}\} \\approx 2\.2 \\times 10\^\{-16\}\$/\$\\varepsilon_{\\text{maq}} = 2^{-53} \\approx 1.1 \\times 10^{-16}\$/' benchmark_tables.tex
perl -pi -e 's/\\sum_\{j=k-w\}\^\{k-1\} c_i\^\{\(j\)\}/\\sum_{t=k-w}^{k-1} c_i^{(t)}/' benchmark_tables.tex
perl -pi -e 's/cada fila de~\$F\$ es \$\\pm e_j\$/cada fila de~\$F\$ es \$\\pm\$ un vector canónico/' benchmark_tables.tex
perl -pi -e 's/\$\\sigma_\{\\min\}\(K\) < \\varepsilon\\,\\sigma_\{\\max\}\(K\)\$/\$\\sigma_{\\min}(K) < 2n\\,\\varepsilon_{\\text{maq}}\\,\\sigma_{\\max}(K)\$/g' benchmark_tables.tex
```

Y a mano, porque dependen de cómo quede el archivo:

1. Borrar la primera línea, `% !TEX root = benchmark_tables_standalone.tex`.
2. Comentar `\newcommand{\nuevo}[1]{...}`, que ya está definido en `main.tex`.
3. Añadir el marcador que recuerda que los resultados no vuelven a hablar de la precisión
   de máquina ni de `eq:error_maquina`:
   `\falta{RECORDATORIO: en los resultados no se vuelve a hablar de la precisión de máquina ni de \eqref{eq:error_maquina}, aunque la sección de condicionamiento la introduce. Decidir si se conecta.}`
4. Restaurar en el glosario de `main.tex` la referencia `(Tabla~\ref{tab:detection_criteria})`.

### Y una cosa que hay que arreglar en ese archivo de todos modos

Hay 11 `---` en el archivo, pero sólo **uno** es puntuación de verdad, en la línea 639:
"en problemas más grandes o peor condicionados --- como los que motivaron el trabajo de
precondicionamiento de Montiel --- el condicionamiento de~$K$ supera la precisión de
máquina". Va contra la norma del documento: ahí sirven comas o paréntesis.

Los otros diez están bien y no hay que tocarlos: cinco en comentarios de LaTeX (líneas 5,
14, 22, 55, 113) y tres como marca de "no aplica" en celdas de tabla (433, 436, 528). Para
esos tres, si se quiere ser tipográficamente estricto, lo habitual es `--` (raya corta) en
lugar de `---`.

---

## 9. Citas verificadas contra `Trefethen-Bau.pdf` (2026-11-10)

El PDF del repo es un escaneo cuya capa de texto está codificada con una fuente sin
mapa Unicode, de modo que `pypdf` devuelve basura. Se verificó **renderizando las
páginas a imagen con PyMuPDF** y leyéndolas. El desfase es **página del PDF = página
del libro + 9** (la página 100 del PDF es la 91 del libro).

Receta para repetirlo:

```python
import fitz
doc = fitz.open("Trefethen-Bau.pdf")
doc[104].get_pixmap(dpi=120).save("/tmp/p104.png")   # = página 95 del libro
```

### 9.1 `\cite[Teorema~12.2]{TrefethenBau1997}` (main.tex:1545) — CORRECTA

Libro p. 95, Lección 12, textual:

> **Theorem 12.2.** *Let $b$ be fixed and consider the problem of computing $x = A^{-1}b$,
> where $A$ is square and nonsingular. The condition number of this problem with respect
> to perturbations in $A$ is $\kappa = \|A\|\|A^{-1}\| = \kappa(A)$.* (12.18)

Es exactamente nuestro `thm:sensibilidad_A`. Además, la deducción que precede al teorema
en esa misma página coincide paso por paso con nuestra demostración: parte de
$(A + \delta A)(x + \delta x) = b$, descarta $(\delta A)(\delta x)$, obtiene
$\delta x = -A^{-1}(\delta A)x$ y concluye $\|\delta x\| \le \|A^{-1}\|\|\delta A\|\|x\|$.

**Dato útil para el recorte de la consistencia:** Trefethen da ese último paso diciendo
solo *"This equation implies $\|\delta x\| \le \|A^{-1}\|\|\delta A\|\|x\|$"*, sin nombrar
la submultiplicatividad. Es decir, basta con la desigualdad $\|Mx\| \le \|M\|\|x\|$ que ya
se sigue de la definición de norma inducida (main.tex:1434). Por tanto se puede eliminar
la Definición de consistencia sin dejar hueco en esa demostración.

### 9.2 `\cite[Lecture~12]{TrefethenBau1997}` para la regla de los dígitos (main.tex:1610) — CORRECTA

Libro p. 95, al final de la misma página, textual:

> *Theorems 12.1 and 12.2 are of fundamental importance in numerical linear algebra, for
> they determine how accurately one can solve systems of equations. If a problem $Ax = b$
> contains an ill-conditioned matrix $A$, one must always expect to "lose
> $\log_{10}\kappa(A)$ digits" in computing the solution, except under very special
> circumstances.*

Si se quiere afinar, se puede citar `[p.~95]` en lugar de `[Lecture~12]`; ambas valen, y
nótese que las dos citas de la tesis (Teorema 12.2 y la regla de los dígitos) caen en esa
misma página.

### 9.3 `\cite[Lecture~13]{TrefethenBau1997}` para $\varepsilon_{\text{maq}} = 2^{-53}$ (main.tex:1607) — CORRECTA

Queda cerrado el pendiente de la sección 7.4 ("verificar en papel"). Libro p. 98, ec. (13.3):

> $\epsilon_{\text{machine}} = \tfrac{1}{2}\beta^{1-t}$ (13.3)
> *This number is half the distance between 1 and the next larger floating point number.*

Con $\beta = 2$ y $t = 53$ (la propia página dice *"24 and 53 for IEEE single and double
precision"*) queda $\varepsilon_{\text{maq}} = \tfrac{1}{2}\cdot 2^{-52} = 2^{-53}
\approx 1.11\times 10^{-16}$. El valor y la cita de la tesis son correctos.

Nota al margen, por si vuelve la confusión de la sección 7.4: en esa misma p. 98 Trefethen
dice que *"the gaps between adjacent numbers are in a relative sense never larger than
$2^{-52} \approx 2.22\times 10^{-16}$"*. Ese $2^{-52}$ es el **hueco**, no la cota del
error de representación; la cota es la mitad, y es la que usamos.
