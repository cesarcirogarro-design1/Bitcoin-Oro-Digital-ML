# **¿Es Bitcoin el "Oro Digital"? Una Evaluación Empírica de Cobertura y Refugio Seguro en el Corto Plazo**

*Autor: César Ciro Garro Sánchez \| Econometría Financiera, Volatilidad Condicional (GARCH) y Machine Learning Aplicado*

# **1\. Introducción: La Narrativa frente a la Evidencia**

La idea de que Bitcoin es el "oro digital" de nuestra época se ha convertido en uno de los relatos más influyentes en los mercados financieros. Esta narrativa se apoya en un dato innegable de su arquitectura: su emisión está limitada por código a 21 millones de unidades, creando una escasez matemática que evoca la rigidez física de la minería de oro. Pero más allá de esta elegante analogía, cabe hacerse una pregunta práctica y directa: en la operativa del día a día, ¿actúa Bitcoin realmente como un escudo protector similar al oro físico, o es simplemente una historia atractiva para tiempos de liquidez abundante?

El propósito de esta investigación es poner a prueba esa narrativa de forma cuantitativa y transparente. Evaluamos si Bitcoin funciona como una cobertura (hedge) en jornadas habituales o como un refugio seguro (safe haven) cuando estalla el pánico en los mercados, analizando datos diarios del período de maduración institucional comprendido entre 2020 y 2026\. Para ello, conectamos la clasificación formal de activos de reserva propuesta por Baur y Lucey (2010) con la psicología de la conducta bajo incertidumbre desarrollada por Kahneman y Tversky (1979).

La conclusión central de esta primera etapa es contundente: en el corto plazo, Bitcoin no se comporta como oro digital. Lejos de ser un ancla de estabilidad cotidiana o un paracaídas en momentos de tensión extrema, Bitcoin opera como un activo de alta especulación, cuyo rumbo diario está dominado por sus propias turbulencias internas y no por la trayectoria del oro físico.

# **2\. La Psicología del Miedo y la Regla del Refugio**

Para entender cómo se mueven los precios en mercados agitados, la teoría económica tradicional resulta insuficiente si ignora la psicología humana. La Teoría Prospectiva de Daniel Kahneman y Amos Tversky (1979) demuestra que las personas no tomamos decisiones de forma neutral: perder un dólar nos causa aproximadamente el doble de dolor emocional que el placer que nos produce ganarlo. Esta cualidad, conocida como aversión a las pérdidas (lambda \> 1), altera profundamente el comportamiento de los inversores.

Cuando surgen malas noticias, la aversión a las pérdidas provoca reacciones exageradas y ventas en desbandada. A nivel de mercado, esto se traduce en dos fenómenos visibles: por un lado, la inestabilidad no se distribuye de manera uniforme, sino que se contagia en rachas o clusters de alta volatilidad (*volatility clustering*); por otro lado, las caídas bruscas y los eventos extremos ocurren con mucha mayor frecuencia de lo que anticiparía una curva de probabilidad normal, generando lo que los estadísticos llaman colas pesadas.

```
                  ┌─────────────────────────────────────────┐
                  │      Teoría Prospectiva (1979)          │
                  │   - Aversión a las Pérdidas (λ > 1)     │
                  │   - Reacción Asimétrica al Riesgo       │
                  └────────────────────┬────────────────────┘
                                       │
                                       ▼
                  ┌─────────────────────────────────────────┐
                  │    Comportamiento Agregado del Mercado  │
                  │   - Agrupamiento de Volatilidad         │
                  │   - Caídas en Racha / Colas Pesadas     │
                  └────────────────────┬────────────────────┘
                                       │
                                       ▼
                  ┌─────────────────────────────────────────┐
                  │   Taxonomía de Baur & Lucey (2010)      │
                  ├────────────────────┬────────────────────┤
                  │ Cobertura (Hedge)  │  Refugio Seguro    │
                  │ Amortiguador en    │  Paracaídas en     │
                  │ días normales      │  momentos de crisis│
                  └────────────────────┴────────────────────┘
```

Frente a esta realidad psicológica, los economistas Dirk Baur y Brian Lucey (2010) establecieron una distinción conceptual clara entre dos tipos de protección financiera:

* **Activo de Cobertura (*Hedge*):** Es aquel que no se mueve en la misma dirección que el resto del mercado durante días ordinarios. Funciona como un amortiguador cotidiano que suaviza los altibajos continuos de una cartera.  
* **Refugio Seguro (*Safe Haven*):** Es un activo especial que conserva su valor o incluso sube de precio precisamente cuando los mercados colapsan y domina la turbulencia. Funciona como un paracaídas de emergencia diseñado para activarse en momentos de pánico.

Determinar si Bitcoin pertenece a alguna de estas dos categorías exige ir más allá de los promedios simples y examinar cómo responde esta criptomoneda en distintos escenarios de inestabilidad.

# **3\. Del Enfoque Lineal al Machine Learning: ¿Por Qué Dar el Salto?**

Durante décadas, la econometría tradicional basada en modelos lineales como los Mínimos Cuadrados Ordinarios (OLS) ha sido la herramienta estándar en finanzas. Sin embargo, cuando analizamos activos complejos y volátiles, la econometría clásica encuentra barreras estructurales. Dar el salto hacia el Machine Learning supervisado no significa descartar el rigor cuantitativo, sino evolucionar hacia herramientas capaces de capturar la verdadera naturaleza del comportamiento humano.

Tres razones fundamentales justifican la necesidad metodológica de dar este salto:

1. **La trampa de la línea recta (Linealidad vs. Efectos Umbral):** La econometría lineal asume una relación proporcional y constante entre variables: supone que si el oro sube un 1%, Bitcoin responderá exactamente de la misma manera en días calmos que en días de crisis. Pero la psicología explicada por Kahneman y Tversky es no lineal. Los inversores no cambian de opinión de forma gradual, sino repentina al cruzar ciertos umbrales de miedo. Los algoritmos de aprendizaje automático basados en árboles de decisión (como Random Forest) no fuerzan una línea recta; dividen los datos en preguntas condicionales ("si la volatilidad supera cierto umbral y el oro cae, ¿qué hace Bitcoin?"), capturando cambios abruptos de régimen.  
2. **La rigidez de los parámetros en el tiempo (Regímenes cambiantes):** Los mercados financieros son sistemas dinámicos que mutan constantemente. La econometría tradicional busca un único parámetro promedio para todo el historial, lo que diluye los momentos de tensión. El Machine Learning evalúa interacciones complejas entre múltiples señales a la vez —como el impulso reciente del precio, las diferencias de retorno y el riesgo acumulado— sin imponer de antemano una fórmula rígida.  
3. **De explicar el pasado a sobrevivir al futuro (Inferencia vs. Predicción fuera de muestra):** La econometría clásica se enfoca en explicar lo que ya ocurrió dentro de una muestra de datos conocidos. El Machine Learning exige superar una prueba más exigente: evaluar si el modelo es capaz de predecir el futuro inmediato sobre datos no vistos (Out-of-Sample). Para garantizar una evaluación honesta y evitar que el modelo 'espíe' respuestas del mañana al entrenar con datos de hoy —un error metodológico conocido como filtración de datos del futuro (look-ahead bias)—, utilizamos un esquema estricto de validación cruzada temporal (TimeSeriesSplit), entrenando al algoritmo únicamente con información pasada.

Es decisivo destacar el puente metodológico utilizado: no abandonamos la econometría. Por el contrario, empleamos un modelo econométrico de volatilidad condicional GARCH(1,1) adaptado a colas pesadas (distribución Student-t) para medir objetivamente el nivel de turbulencia del mercado, y le entregamos esa medición cuantitativa como insumo inteligente al modelo de Machine Learning.

# **4\. Cómo Pusimos a Prueba la Hipótesis (2020–2026)**

Para comprobar experimentalmente el comportamiento de Bitcoin frente al oro, diseñamos un proceso secuencial dividido en tres etapas clave dentro de la plataforma de análisis cuantitativo:

1. **Etapa 1 — Medir el pulso real de cada activo:** Recopilamos las series históricas diarias de precios de Bitcoin y Oro entre 2020 y 2026\. Para hacer comparables dos activos con magnitudes tan distintas, transformamos los precios en variaciones porcentuales diarias. Luego, aplicamos la herramienta econométrica GARCH(1,1) con ajuste por colas pesadas para estimar la inestabilidad interna acumulada de Bitcoin en cada jornada.  
2. **Etapa 2 — Construir señales sin mirar al futuro:** Construimos una matriz de indicadores recopilados estrictamente al cierre del día anterior: rendimientos previos, indicadores de inercia o momentum, la correlación móvil mensual de 21 días entre ambos activos (Corr\_BTC\_GOLD\_21d) y la estimación de volatilidad interna. La evaluación se realizó mediante ventanas temporales progresivas (TimeSeriesSplit), simulando la experiencia real de un inversor que toma decisiones hoy usando solo datos de ayer.  
3. **Etapa 3 — El duelo predictivo fuera de muestra:** Enfrentamos un modelo lineal clásico (Regresión Logística / OLS) contra un algoritmo no lineal de aprendizaje automático (Random Forest). La meta fue determinar si la información combinada del oro y el riesgo del mercado permite predecir con precisión la dirección que tomará Bitcoin al día siguiente.

# **5\. Qué Dijeron los Datos: Cuatro Hallazgos Contundentes**

El contraste cuantitativo entre los modelos tradicionales y de Machine Learning ofreció un panorama claro sobre la dinámica de Bitcoin:

| Indicador de Evaluación | Modelo Lineal Clásico (OLS / Logística) | Modelo No Lineal (Random Forest) | Significado Práctico para el Inversor |
| :---- | :---- | :---- | :---- |
| **Memoria de Turbulencia (Persistencia GARCH)** | No aplicable | **0.99** (Casi total) | Las rachas agitadas en Bitcoin tardan mucho tiempo en disiparse. |
| **Peso del Riesgo Propio (Volatilidad GARCH)** | No aplicable | **15.05%** | La inestabilidad interna domina el comportamiento del activo. |
| **Peso del Oro Rezagado y Correlación** | No aplicable | **8.20% – 9.00%** | El oro apenas influye en el rumbo inmediato de Bitcoin. |
| **Acierto Direccional (Fuera de Muestra)** | **50.08%** | **50.08%** | Equivalente a lanzar una moneda al aire (desempeño aleatorio). |
| **Capacidad de Separación (ROC-AUC)** | **0.5105** | **0.5095** | Sin capacidad demostrable para anticipar subidas o caídas. |

Los cuatro hallazgos principales se resumen de la siguiente manera:  
**1\. Una turbulencia que tarda en apagarse:** La suma de los coeficientes de inestabilidad en el modelo GARCH alcanza un valor de **0.99**. Esto indica que cuando Bitcoin entra en una racha agitada, la turbulencia permanece en el sistema por mucho tiempo, exhibiendo una dinámica de alta volatilidad diametralmente opuesta a la calma del oro.

**2\. Bitcoin mira su propio ombligo, no al oro:** Al evaluar qué datos resultaron más útiles para el algoritmo Random Forest, la propia volatilidad previa de Bitcoin explicó el **15.05%** de la estructura del modelo. En cambio, el retorno del oro aportó solo un **9.00%** y la correlación entre ambos se ubicó al final con apenas un **8.20%**.

```
      IMPORTANCIA DE CARACTERÍSTICAS EN EL ALGORITMO (RANDOM FOREST)
      ──────────────────────────────────────────────────────────────
      Volatilidad GARCH (t-1)  │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 15.05%
      Otras Variables Propias  │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 67.75%
      Retorno Rezagado ORO     │ ▓▓▓▓▓ 9.00%
      Corr. Móvil 21d (BTC-ORO)│ ▓▓▓▓ 8.20%
      ──────────────────────────────────────────────────────────────
```

**3\. El veredicto de la moneda al aire:** Al probar los modelos sobre datos no vistos, la Regresión Logística y el modelo Random Forest acertaron la dirección diaria de Bitcoin exactamente en el **50.08%** de las veces, con índices de capacidad discriminatoria (ROC-AUC) de 0.5105 y 0.5095. Dado que un modelo completamente aleatorio obtendría un 50%, conocer el comportamiento del oro no otorga ninguna ventaja predictiva sobre lanzar una moneda al aire.

```
      PRECISIÓN DIRECCIONAL FUERA DE MUESTRA (OUT-OF-SAMPLE)
      ──────────────────────────────────────────────────────────────
      Azar (Moneda al aire)    │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 50.00%
      Regresión Logística      │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 50.08%
      Random Forest            │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 50.08%
      ──────────────────────────────────────────────────────────────
```

**4\. Ni cobertura ni refugio en el diario:** Los datos desmintieron ambas hipótesis en frecuencia diaria: Bitcoin no amortigua riesgos cotidianos como cobertura ni actúa como un refugio estable en tormentas de corto plazo.

# **6\. Conclusiones, Fronteras del Estudio y el Siguiente Paso**

La lección principal para cualquier participante del mercado es clara: calificar a Bitcoin como "oro digital" en el horizonte diario representa un error empírico. Bitcoin se comporta como un activo joven, con una dinámica especulativa marcada por la aversión a las pérdidas y por ciclos de inestabilidad endógena.  
Finalmente, debemos señalar las fronteras delimitadas en esta primera etapa: el análisis se centró en la relación directa y bilateral entre Bitcoin y el Oro en frecuencia diaria. Esta fase no evaluó aún la respuesta de Bitcoin frente a desplomes severos en el mercado accionario general (como caídas extremas del índice S\&P 500 en sus percentiles más críticos).  
Esta delimitación define nuestra agenda de trabajo para la Etapa 2:

1. **Incorporación del S\&P 500 y Días de Pánico Bursátil:** Incluiremos el índice bursátil S\&P 500 e identificaremos explícitamente los días de caídas extremas (cuantiles del 5% y 1%) para comprobar si el refugio seguro aparece frente a colapsos de la renta variable tradicional.  
2. **Integración de Tasas Reales y Liquidez Global:** Analizaremos la influencia de las tasas de interés reales y los ciclos de Liquidez Global (siguiendo el marco analítico de Michael Howell). Esto permitirá descubrir si la facultad de Bitcoin para actuar como reserva o refugio contra la debilidad fiduciaria no ocurre en el día a día, sino en horizontes temporales más amplios impulsados por expansiones monetarias globales.

---

# **7\. Referencias Bibliográficas**

* Baur, D. G., & Lucey, B. M. (2010). Is Gold a Hedge or a Safe Haven? An Analysis of Stocks, Bonds and Gold. *The Financial Review*, 45(2), 217–229.  
* Géron, A. (2022). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow* (3rd ed.). O'Reilly Media.  
* Howell, M. J. (2020). *Capital Wars: The Rise of Global Liquidity*. Palgrave Macmillan.  
* James, G., Witten, D., Hastie, T., & Tibshirani, R. (2023). *An Introduction to Statistical Learning with Applications in Python (ISLP)*. Springer.  
* Kahneman, D., & Tversky, A. (1979). Prospect Theory: An Analysis of Decision under Risk. *Econometrica*, 47(2), 263–291.  
* López de Prado, M. (2018). *Advances in Financial Machine Learning*. Wiley.

