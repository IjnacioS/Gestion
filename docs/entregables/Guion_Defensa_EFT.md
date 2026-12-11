# Guion Simple — Examen Final Transversal (EFT SCY1102)

**Proyecto:** Sistema de Alerta Temprana en Matemáticas  
**Equipo:** Ignacio Sobarzo · Diego Yañez · Felipe Espinoza | **Docente:** Michael Palomino B.  
**Presentación:** `Presentacion_EFT_Caso1_Matematicas.pptx` (10 láminas)  
**Tiempo:** 10 minutos, con demo en vivo. La nota es **individual** y habrá **preguntas cruzadas**.

> **Truco:** cada lámina tiene las mismas palabras en negrita que este guion. Si te olvidas, lee la lámina en voz alta y ya está.

---

## 1. Reparto de tiempo

| Lámina | Tema | Tiempo | Quién |
| :---: | :--- | :---: | :--- |
| 1 | Portada | 0:20 | Ignacio |
| 2 | Problema y actores | 0:50 | Ignacio |
| 3 | Requerimientos | 1:00 | Ignacio |
| 4 | Alcance y metodología | 0:50 | Ignacio |
| 5 | Sesgos en datos y algoritmo, e impactos éticos | 1:00 | Felipe |
| 6 | Costos | 0:50 | Felipe |
| 7 | Riesgos | 0:50 | Felipe |
| 8 | Resultados | 0:55 | Diego |
| 9 | Demo en vivo | 1:55 | Diego |
| 10 | GitHub y cierre | 1:10 | Ignacio |

---

## 2. Qué decir en cada lámina

### 1. Portada — Ignacio
"Buenas tardes profesor. Somos Ignacio, Diego y Felipe. Presentamos nuestro **sistema de alerta temprana para matemáticas**."

### 2. Problema y actores — Ignacio
"El colegio se entera de las malas notas **al final del semestre**, cuando ya es tarde. Nuestro objetivo es **avisar a tiempo** quién necesita apoyo, con datos que el colegio ya tiene.
Participan **Dirección**, que decide; **UTP**, que asigna tutorías; **docentes y Orientación**, que acompañan; y **TI**, que mantiene el sistema.
Usamos **10 millones de registros** anónimos. Quien saque **menos de 68 puntos** necesita tutoría: es el 25% con más riesgo. Lo mostramos como un **semáforo de 3 niveles**."

### 3. Requerimientos — Ignacio
"Aplicamos su corrección y validamos todo con **UTP**: separamos **lo que hace el sistema (RF)** de **cómo debe funcionar (RNF)**, priorizando lo obligatorio de lo importante.
Como **obligatorios**, el sistema **muestra los factores que influyen** (RF1), **calcula el riesgo** alto, medio o bajo (RF2), **explica cada resultado** (RF3) y **da recomendaciones** (RF5). Como **importantes**, **muestra todo en un panel por curso** (RF4) y **descarga la lista en Excel** (RF6).
Además cumple con ser **preciso, rápido, privado, justo y seguro**."

### 4. Alcance, entregables y metodología — Ignacio
"¿Qué le entregamos concretamente al colegio? Un **panel web interactivo para predecir notas**, un **script automático por curso** y un **informe de gestión**. Con esto ayudamos directamente a UTP a **enfocar sus tutorías a tiempo**, antes de que los alumnos reprueben, en vez de reaccionar tarde a fin de año. **No incluimos** conectarnos al libro de clases ni que el sistema decida solo.
Trabajamos con **10 semanas, sin presupuesto para licencias y un equipo de 3 personas**, usando **CRISP-DM** en cinco pasos simples — **entender, explorar, preparar, modelar y entregar** — todo ordenado en GitHub."

### 5. Sesgos en datos y algoritmo, e impactos éticos — Felipe
"Vimos tres cosas.
**Sesgos en los datos:** las notas ya reflejan diferencias entre familias, no hay datos de bienestar emocional y las horas de estudio las informa el propio alumno.
**Sesgos en el algoritmo:** podría aprender el origen social del alumno y repetir desigualdades, y solo ve números, no la situación personal.
**Impactos éticos:** discriminar, **etiquetar a un alumno** y que el profesor espere menos de él, y el manejo de **datos de menores**.
Lo consideramos así: **sin RUT ni nombres, sin género ni etnia**, revisamos que el error sea parecido en todos los grupos, y **la decisión final siempre es del profesor**."

### 6. Costos — Felipe
"Comparamos dos opciones en pesos chilenos separando licencias, equipo y horas de trabajo.
**Opción A, software libre:** **$0 en licencias**, **$350 mil** en mejora de equipo local, **$1 millón 800 mil** en horas de desarrollo del equipo humano y **$300 mil** al año de mantención: **2 millones 450 mil pesos el primer año**.
**Opción B, plataforma pagada en la nube:** **$3 millones 600 mil** al año en licencias y servidores más **$4 millones 500 mil** en horas de integración: **8 millones 100 mil pesos el primer año**.
Elegimos la **A**: cuesta casi un tercio, ahorra más de 5,6 millones y hace todo lo que necesita el colegio."

### 7. Riesgos — Felipe
"Evaluamos probabilidad e impacto en cuatro tipos de riesgo.
**Ético (probabilidad media, impacto alto — nivel ALTO):** discriminar o etiquetar; lo evitamos sin género ni etnia y dejando la decisión en manos del profesor.
**Técnico, legal y financiero (nivel MEDIO):** que falten datos o el modelo falle, filtrar datos de menores, o gastar de más; los controlamos con avisos en el panel, datos anónimos y software gratis.
Un riesgo **sí ocurrió**: los datos no traían **bienestar emocional**. No inventamos nada: lo dejamos avisado en el panel y propusimos una encuesta futura."

### 8. Resultados — Diego
"El modelo se equivoca en promedio **4,5 puntos** de 100. **9 de cada 10** estimaciones quedan a menos de 10 puntos, y detecta a **9 de cada 10** alumnos en riesgo antes de la prueba. Tiene **43% menos error** que adivinar el promedio.
Lo que más pesa es la **asistencia**; el origen familiar casi no influye. Usamos 9 datos que el colegio conoce al inicio y sacamos las otras notas, porque no se conocen a tiempo, y también género y etnia."

### 9. Demo en vivo — Diego
*(Abrir el navegador en `localhost:8501`.)*
"**Uno:** en el resumen vemos lo importante para el colegio.
**Dos:** en el simulador **bajo la asistencia** de un alumno y el semáforo **cambia a rojo**.
**Tres:** subo el **archivo del curso** (`ejemplo_curso_demo.csv`) y sale **la lista de quién necesita tutoría**, lista para descargar.
Y si el modelo empieza a fallar, el sistema **avisa a TI**."

### 10. GitHub y cierre — Ignacio
"Todo quedó controlado en **GitHub** con las entregas al 100%. Resolvimos **tres problemas**: un archivo gigante que resolvimos con una muestra, archivos repetidos que ordenamos, y la falta de bienestar emocional que avisamos en el panel.
Conclusión: un sistema **simple, justo y gratis** que avisa a tiempo. Próximos pasos: **conectar la asistencia mensual**, **agregar una encuesta de bienestar** y **probarlo un semestre con UTP**. Muchas gracias."

---

## 3. Preguntas que pueden hacerte (respuestas cortas)

1. **¿Qué es un sesgo?** Cuando los datos o el modelo tratan distinto a ciertos grupos sin que sea justo.
2. **¿Cómo evitaron el sesgo?** Sin género ni etnia, sin RUT, revisando que el error sea parecido en todos los grupos y con decisión del profesor.
3. **¿Qué es etiquetar?** Decirle "en riesgo" a un alumno puede hacer que el profe espere menos de él. Por eso el sistema solo avisa.
4. **¿Por qué la opción A?** Cuesta casi un tercio, no paga licencias y hace lo mismo.
5. **¿Qué riesgo sí ocurrió?** No había datos de bienestar emocional; lo avisamos y propusimos una encuesta.
6. **¿Por qué cambiaron los requerimientos?** Por su corrección: limpiar datos es una tarea nuestra; los RF son lo que hace el sistema.
7. **¿De dónde sale el 68?** Es el límite del 25% de notas más bajas. Lo definimos nosotros con UTP.
8. **¿Por qué sacaron las otras notas?** Porque se conocen al final del semestre, no a tiempo para avisar.
9. **¿Qué pasa si el modelo falla?** El sistema compara con las notas reales y, si el error sube mucho, avisa a TI.
10. **¿Qué es lo que más pesa?** La asistencia a clases.
