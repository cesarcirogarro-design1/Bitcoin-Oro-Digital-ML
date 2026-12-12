# **¿Es Bitcoin el "Oro Digital"? Una Evaluación Empírica de Cobertura y Dinámica Predictiva en el Corto Plazo**

*Autor: César Ciro Garro Sánchez \| Econometría Financiera, Volatilidad Condicional (GARCH) y Machine Learning Aplicado*

# **1\. Introducción: La Narrativa frente a la Evidencia**

La idea de que Bitcoin constituye el "oro digital" de nuestra época se ha consolidado como una de las narrativas más influyentes en los mercados financieros contemporáneos. Dicha tesis se fundamenta en un principio arquitectónico verificable: una emisión matemáticamente acotada por protocolo a 21 millones de unidades, lo que emula la rigidez de oferta y la dificultad de extracción del oro físico. Sin embargo, más allá de la analogía conceptual, surge una interrogante empírica fundamental: en la operativa financiera diaria, ¿se comporta verdaderamente Bitcoin como el oro físico proporcionando cobertura frente a sus movimientos, o actúa como un activo especulativo dominado por su propia dinámica de volatilidad?

El objetivo de esta investigación es someter a prueba dicha narrativa con estricto rigor cuantitativo. Para ello, delimitamos con precisión el alcance de esta primera etapa: analizamos la relación bilateral diaria entre Bitcoin spot (BTC-USD, cotización continua 24/7 con corte a las 00:00 UTC) y el contrato continuo de futuros del oro en COMEX (GC=F, proxy líquido estándar de mercado abierto con cierre a las 13:30 ET y negociación de lunes a viernes) durante el período comprendido entre el 17 de octubre de 2014 y el 30 de octubre de 2026, totalizando 3,027 observaciones hábiles sincronizadas al calendario bursátil del oro. Si bien los retornos diarios de los futuros exhiben una equivalencia económica prácticamente perfecta con el oro físico al contado (con una correlación superior a 0.99 respecto al spot), esta elección introduce consideraciones operativas inevitables: una asimetría de calendario (donde los retornos de Bitcoin del día lunes incorporan la acumulación de volatilidad del fin de semana) y un leve desfase horario intradía entre ambos mercados.

Los hallazgos empíricos de esta etapa son concluyentes en tres dimensiones clave:

* En el plano contemporáneo, Bitcoin exhibe una correlación positiva débil con el oro (R² \= 0.008 y un coeficiente exógeno de \+0.31 en la ecuación de media condicional GARCH; véase Tabla 1), lo que descarta que actúe como un instrumento de cobertura estricta frente al oro en jornadas ordinarias.  
* Fuera de muestra, los algoritmos de clasificación supervisada alimentados con variables rezagadas del oro y volatilidad condicional alcanzan una precisión direccional de apenas 50.08% (véase Tabla 2 y Figura 3), un desempeño estadísticamente indistinguible del azar (50.00%) e inferior a la regla base ingenua de predecir sistemáticamente alzas (52.40%).  
* Delimitamos con honestidad metodológica que la contrastación formal de la condición de refugio seguro (safe haven) frente a desplomes bursátiles sistémicos (caídas extremas del S\&P 500\) corresponde a la Etapa 2, de conformidad con la especificación de Baur y Lucey (2009).

# **2\. Marco Teórico: Teoría Prospectiva y la Taxonomía de Baur y Lucey (2009)**

Para comprender el comportamiento de los precios bajo condiciones de incertidumbre, los supuestos de racionalidad perfecta de la economía neoclásica resultan insuficientes. La Teoría Prospectiva desarrollada por Daniel Kahneman y Amos Tversky (1979; Tversky y Kahneman, 1992\) demuestra que los agentes económicos evalúan los resultados financieros en términos de ganancias y pérdidas respecto a un punto de referencia neutro, y no sobre el nivel de riqueza total. Esta evaluación opera mediante una función de valor con curvatura asimétrica: cóncava en el dominio de las ganancias (aversión al riesgo), convexa en el dominio de las pérdidas (búsqueda de riesgo para eludir la consolidación de pérdidas) y marcadamente más empinada ante pérdidas que ante ganancias equivalentes debido al coeficiente de aversión a las pérdidas (λ \> 1).

A nivel agregado de mercado, la literatura de econometría financiera y finanzas conductuales (Engle, 1982; Bollerslev, 1986; Baur y Lucey, 2009\) sostiene que estas asimetrías psicológicas suelen manifestarse en dos regularidades empíricas que nuestro estudio somete a verificación directa en la serie de Bitcoin: en primer lugar, los choques informativos negativos desencadenan sobre-reacciones que se traducen en agrupamiento de volatilidad (volatility clustering), donde períodos de alta turbulencia son seguidos por períodos igualmente turbulentos; en segundo lugar, los eventos extremos y caídas abruptas ocurren con una frecuencia notablemente superior a la predicha por una distribución gaussiana, generando distribuciones de retornos con colas pesadas (fat tails). Como se analiza empíricamente más adelante, ambas regularidades se contrastan formalmente mediante el diagnóstico de heterocedasticidad condicional ARCH-LM (Sección 3\) y se cuantifican con rigor econométrico en la Tabla 1 (Sección 5\) a través de la persistencia integrada unitaria (α \+ β \= 1.000) y el bajo parámetro de grados de libertad t-Student (ν \= 3.06) (véase Figura 1).

**Figura 1: Puente Conceptual entre la Teoría Prospectiva (1979) y la Taxonomía de Baur y Lucey (2009)**

```
                  ┌─────────────────────────────────────────┐
                  │      Teoría Prospectiva (1979)          │
                  │   - Aversión a las Pérdidas (λ > 1)     │
                  │   - Función de Valor Asimétrica         │
                  └────────────────────┬────────────────────┘
                                       │
                                       ▼
                  ┌─────────────────────────────────────────┐
                  │    Comportamiento Agregado del Mercado  │
                  │   - Agrupamiento de Volatilidad         │
                  │   - Colas Pesadas (Leptocurtosis)       │
                  └────────────────────┬────────────────────┘
                                       │
                                       ▼
                  ┌─────────────────────────────────────────┐
                  │   Taxonomía de Baur & Lucey (2009)      │
                  ├────────────────────┬────────────────────┤
                  │ Cobertura (Hedge)  │  Refugio Seguro    │
                  │ Correlación nula   │  Correlación nula  │
                  │ o negativa en días │  o negativa en     │
                  │ normales           │  estrés extremo    │
                  └────────────────────┴────────────────────┘
```

Sobre este marco conductual, Dirk Baur y Brian Lucey (2009) formalizaron tres funciones esenciales que un activo puede desempeñar dentro de una estructura de portafolio:

* **Diversificador (Diversifier):** Activo que mantiene una correlación positiva pero imperfecta con otro activo o portafolio en promedio.  
* **Activo de Cobertura (Hedge):** Activo cuya correlación con otro activo o portafolio de referencia es nula o negativa en promedio durante condiciones normales de mercado.  
* **Refugio Seguro (Safe Haven):** Activo cuya correlación con el mercado de referencia es nula o negativa específicamente durante los episodios de caída más severa (el 5%, 2.5% o 1% de las peores jornadas bursátiles), compensando o aislando al portafolio cuando más se necesita, sin exigir que esa relación inversa se mantenga en días tranquilos.

En esta Etapa 1 nos concentramos deliberadamente en la relación bilateral directa entre BTC-USD y GC=F para responder si Bitcoin comparte la dinámica del oro y si la información de este último aporta valor predictivo sobre la criptomoneda. Se analiza si Bitcoin funciona como cobertura diaria ante las oscilaciones del oro (véase Tabla 1\) o si añade capacidad predictiva direccional (véase Tabla 2). La evaluación de la condición formal de refugio seguro frente a cuantiles extremos del mercado accionario (S\&P 500\) se reserva metódicamente para la Etapa 2\.

# **3\. Por Qué Combinar Econometría GARCH con Machine Learning**

La integración de técnicas econométricas de series de tiempo con algoritmos de Machine Learning en el cuaderno ML-BTC-ORO.ipynb responde a una rigurosa división de tareas analíticas:

Esta sinergia metodológica se estructura en tres pilares operativos:

1. **Diagnóstico de estacionariedad y heterocedasticidad:** Las pruebas ADF y KPSS confirman que las series de precios en niveles son integradas de orden 1, I(1), mientras que las series de retornos logarítmicos son estacionarias, I(0). Una estimación lineal preliminar por OLS entre retornos diarios de Bitcoin y Oro arroja un coeficiente de determinación marginal (R² \= 0.008; véase Tabla 1). Asimismo, el contraste ARCH-LM rechaza de forma categórica la hipótesis de varianza constante, demandando la modelación explícita de la heterocedasticidad condicional.  
2. **Modelado de colas pesadas mediante GARCH(1,1)-t:** Guiado por el Criterio de Información Bayesiano (BIC), se selecciona un modelo GARCH(1,1) con innovaciones bajo distribución t-Student, el cual supera a los modelos gaussianos al capturar simultáneamente el agrupamiento de volatilidad y la marcada leptocurtosis de Bitcoin (grados de libertad estimados ν \= 3.06 y persistencia total α \+ β \= 1.000; véase Tabla 1).  
3. **No linealidad y validación cronológica progresiva (TimeSeriesSplit):** Mientras la econometría parametriza la varianza condicional, los algoritmos de clasificación supervisada (Regresión Logística frente a Random Forest) exploran interacciones no lineales entre 9 predictores rezagados bajo un esquema de validación temporal expansiva en 5 etapas consecutivas (TimeSeriesSplit). A diferencia de la validación aleatoria tradicional —que mezcla fechas y contamina el entrenamiento con información futura—, este procedimiento entrena el modelo exclusivamente con datos históricos acumulados hasta cada fecha de corte y lo evalúa en el bloque cronológico inmediatamente posterior, replicando con rigor las condiciones reales de operación en el mercado (véanse Tabla 2 y Figuras 2 y 3).

# **4\. Diseño Empírico y Datos (ML-BTC-ORO.ipynb, 2014–2026)**

El diseño experimental implementado en el cuaderno ML-BTC-ORO.ipynb se articula con estricta fidelidad empírica en las siguientes tres etapas:

1. **1\. Datos y sincronización temporal:** Se extrajeron las cotizaciones diarias de cierre de Bitcoin al contado (BTC-USD, mercado continuo 24/7 con corte 00:00 UTC) y el contrato de futuros continuos de oro en COMEX (GC=F, proxy estándar de referencia bursátil de lunes a viernes con liquidación a las 13:30 ET) desde el 17 de octubre de 2014 hasta el 30 de octubre de 2026\. La base resultante consolida 3,027 observaciones hábiles alineadas al régimen de negociación del oro. Desde el punto de vista analítico, los retornos diarios de los futuros exhiben una equivalencia económica prácticamente perfecta con el oro físico spot (correlación \> 0.99), pero introducen dos consideraciones estructurales: una asimetría de calendario (donde la sesión de los lunes en Bitcoin acumula la actividad transaccional del fin de semana) y un desfase horario intradía entre el corte de los futuros y el cierre del día cripto.  
2. **2\. Modelado econométrico OLS y GARCH(1,1)-t:** Se estimó la relación contemporánea OLS y la especificación GARCH(1,1) con errores t-Student (ν \= 3.06) incorporando el retorno del oro como variable exógena en la ecuación de la media condicional (coeficiente \= 0.31, t \= 6.75) y coeficientes de varianza condicional α \= 0.122 y β \= 0.878, arrojando una persistencia de volatilidad integrada α \+ β \= 1.000.  
3. **3\. Ingeniería de 9 predictores rezagados y evaluación fuera de muestra:** Se estructuraron 9 características rezagadas en t-1: retornos propios rezagados (BTC\_Ret\_lag1, etc.), retornos rezagados del oro, indicadores de momentum, correlación móvil de 21 días (Corr\_BTC\_GOLD\_21d), diferencial de retornos y la volatilidad condicional estimada. Los clasificadores supervisados se evaluaron mediante validación temporal expansiva en 5 etapas consecutivas (TimeSeriesSplit, explicada en la Sección 3\) frente a la regla base de clase mayoritaria (52.40% de jornadas con rentabilidad positiva; véase Tabla 2).

# **5\. Resultados Empíricos: Qué Muestran Realmente las Tablas**

Los resultados cuantitativos obtenidos en las ejecuciones del cuaderno ML-BTC-ORO.ipynb se presentan de forma estructurada en dos tablas analíticas: el diagnóstico econométrico y modelado GARCH en la Tabla 1, y la evaluación predictiva fuera de muestra en la Tabla 2\.

**Tabla 1: Diagnóstico Econométrico y Especificación GARCH(1,1)-t (BTC-USD vs. GC=F, 2014–2026)**

| Dimensión / Métrica | Especificación / Modelo | Valor Numérico Real | Interpretación Empírica |
| :---- | :---- | :---- | :---- |
| **Estacionariedad** | ADF / KPSS | Precios I(1); Retornos I(0) | Precios no estacionarios; retornos estacionarios confirmados. |
| **Relación Contemporánea** | Regresión OLS (BTC \~ Oro) | **R² \= 0.008** | El oro explica menos del 1% de la varianza diaria de Bitcoin. |
| **Efecto Exógeno del Oro** | Media GARCH(1,1)-t | **Coef. \= 0.31 (t \= 6.75)** | Significativo pero positivo; refuta cobertura inversa en el diario. |
| **Parámetros de Varianza** | GARCH(1,1)-t | **α \= 0.122 \| β \= 0.878** | Persistencia total de volatilidad (α \+ β \= 1.000, proceso integrado). |
| **Forma Distribucional** | Grados de libertad t-Student | **ν \= 3.06** | Colas sumamente pesadas; rechazo total de normalidad gaussiana. |

**Tabla 2: Evaluación Predictiva Fuera de Muestra e Importancia de Variables (TimeSeriesSplit, 5 etapas consecutivas)**

| Dimensión / Métrica | Especificación / Modelo | Valor Numérico Real | Interpretación Empírica |
| :---- | :---- | :---- | :---- |
| **Línea Base Ingenua** | Regla "Siempre Sube" | **52.40%** | Proporción empírica incondicional de días alcistas en la muestra. |
| **Precisión Direccional ML** | Regresión Logística (CV-5) | **50.08% (±2.94%) \| AUC 0.5105** | Indistinguible del azar (50.00%) e inferior a la regla base (52.40%). |
| **Precisión Direccional ML** | Random Forest (CV-5) | **50.08% (±1.31%) \| AUC 0.5095** | Sin capacidad predictiva demostrable fuera de muestra. |
| **Importancia de Variables** | Feature Importance (RF) | **8% – 15% por variable** | Distribución plana; BTC\_Ret\_lag1 al frente; oro suma \~40% de ruido. |

A partir de esta evidencia empírica se derivan cuatro hallazgos fundamentales:  
**1\. Volatilidad integrada y colas extremas (α \+ β \= 1.000, ν \= 3.06):** Los choques sobre la volatilidad de Bitcoin presentan persistencia unitaria y una estructura de errores marcadamente leptocúrtica (ν \= 3.06; véase Tabla 1), exhibiendo un comportamiento gobernado por regímenes de incertidumbre prolongados, incompatible con la estabilidad atribuida al oro físico.

**2\. Comovimiento contemporáneo débil con el oro (R² \= 0.008, coef. \+0.31):** Si bien el término del oro resulta significativo en la ecuación condicional (t \= 6.75; véase Tabla 1), su signo positivo descarta una cobertura inversa frente al oro y su poder explicativo conjunto es testimonial (menos del 1% de la varianza diaria).

**Figura 2: Importancia Relativa de Predictores en Random Forest**

```
      IMPORTANCIA DE CARACTERÍSTICAS EN EL ALGORITMO (RANDOM FOREST)
      ──────────────────────────────────────────────────────────────
      BTC_Ret_lag1             │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 14.5% - 15.0%
      Volatilidad GARCH (t-1)  │ ▓▓▓▓▓▓▓▓▓▓▓ 11.0% - 12.0%
      Otras Variables Propias  │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 33.0% - 35.0%
      Variables Ligadas al Oro │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 38.0% - 41.0%
      ──────────────────────────────────────────────────────────────
      Distribución plana (8% a 15% por predictor): Ruido sin señal dominante.
```

**3\. Ausencia total de poder predictivo fuera de muestra (50.08% vs. 52.40% base):** En la evaluación fuera de muestra con TimeSeriesSplit, tanto la Regresión Logística (50.08% ± 2.94%, AUC 0.5105) como el Random Forest (50.08% ± 1.31%, AUC 0.5095) empatan con el azar puro y quedan por debajo del 52.40% obtenido por la regla trivial de predecir siempre alza (véase Tabla 2 y Figura 3).

**Figura 3: Comparación de Precisión Direccional Fuera de Muestra**

```
      PRECISIÓN DIRECCIONAL FUERA DE MUESTRA (OUT-OF-SAMPLE)
      ──────────────────────────────────────────────────────────────
      Regla Base ("Siempre sube")│ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 52.40%
      Regresión Logística / RF   │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 50.08%
      Azar (Moneda al aire)      │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 50.00%
      ──────────────────────────────────────────────────────────────
```

**4\. Importancias planas en Random Forest (8% – 15% por predictor):** Ninguna característica ejerce dominancia explicativa sobre el ensamble; el conjunto de predictores asociados al oro aporta aproximadamente un 40% de importancia total repartido uniformemente, evidenciando ausencia de canal informativo direccional en frecuencia diaria (véase Tabla 2 y Figura 2).

# **6\. Limitaciones Metodológicas y Agenda para la Etapa 2**

En coherencia con los principios de transparencia académica y reproducibilidad científica, explicitamos cuatro fronteras metodológicas de esta primera entrega que definen la hoja de ruta investigativa inmediata:

1. **Ausencia del mercado accionario y cuantiles de crisis (Baur y Lucey, 2009):** Esta Etapa 1 se circunscribió a la dinámica bilateral Bitcoin-Oro. La contrastación formal de la condición de refugio seguro frente al riesgo sistémico se implementará en la Etapa 2 mediante la regresión de retornos de Bitcoin frente al S\&P 500 bajo cuantiles extremos (10%, 5% y 1%), incorporando simultáneamente métricas de Liquidez Global (Howell, 2020).  
2. **Reestimación GARCH en ventana creciente (Expanding Window):** En la versión actual, la volatilidad condicional se calculó previamente sobre la muestra completa, lo cual introduce una leve filtración prospectiva en los parámetros GARCH. En la siguiente iteración se reestimará de forma estrictamente endógena en cada ventana temporal de entrenamiento, acompañándose de matrices de confusión exhaustivas.  
3. **Sincronización horaria y activo subyacente (GC=F vs. Spot):** El empleo de contratos de futuros COMEX (GC=F) en días hábiles frente al mercado continuo 24/7 de Bitcoin (BTC-USD con cierre a las 00:00 UTC) genera un desfase temporal intradía entre los cierres de cotización que será corregido mediante sincronización de marcas temporales spot.  
4. **Transición hacia el pronóstico de volatilidad (HAR y Ensambles ML):** Considerando que la dirección diaria de los retornos resulta impredecible mientras que la estructura de volatilidad presenta alta persistencia, el siguiente cuaderno investigativo se enfocará en predecir la volatilidad realizada mediante modelos Heterogeneous Autoregressive (HAR) y ensambles no lineales.

---

# **7\. Referencias Bibliográficas**

* Baur, D. G., & Lucey, B. M. (2009 / 2010). Is Gold a Hedge or a Safe Haven? An Analysis of Stocks, Bonds and Gold. *The Financial Review*, 45(2), 217–229. (Working paper version, February 2009).  
* Bollerslev, T. (1986). Generalized Autoregressive Conditional Heteroskedasticity. *Journal of Econometrics*, 31(3), 307–327.  
* Box, G. E. P., Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. (2015). *Time Series Analysis: Forecasting and Control* (5th ed.). Wiley.  
* Enders, W. (2014). *Applied Econometric Time Series* (4th ed.). Wiley.  
* Engle, R. F. (1982). Autoregressive Conditional Heteroscedasticity with Estimates of the Variance of United Kingdom Inflation. *Econometrica*, 50(4), 987–1007.  
* Géron, A. (2022). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow* (3rd ed.). O'Reilly Media.  
* Howell, M. J. (2020). *Capital Wars: The Rise of Global Liquidity*. Palgrave Macmillan.  
* James, G., Witten, D., Hastie, T., & Tibshirani, R. (2023). *An Introduction to Statistical Learning with Applications in Python (ISLP)*. Springer.  
* Kahneman, D., & Tversky, A. (1979). Prospect Theory: An Analysis of Decision under Risk. *Econometrica*, 47(2), 263–291.  
* López de Prado, M. (2018). *Advances in Financial Machine Learning*. Wiley.  
* Tversky, A., & Kahneman, D. (1992). Advances in Prospect Theory: Cumulative Representation of Uncertainty. *Journal of Risk and Uncertainty*, 5(4), 297–323.

