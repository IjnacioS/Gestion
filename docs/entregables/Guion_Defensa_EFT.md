# Guion Concreto de Defensa — Examen Final Transversal (EFT SCY1102)

**Proyecto:** Caso 1 — Sistema de Alerta Temprana en Matemáticas  
**Equipo:** Ignacio Sobarzo · Diego Yañez · Felipe Espinoza | **Docente:** Michael Palomino B.  
**Presentación:** `Presentacion_EFT_Caso1_Matematicas.pptx` (**10 láminas limpias, sin jerga rara**)  
**Tiempo Total:** 10 minutos exactos (incluye **Demo en Vivo** del modelo en Streamlit)  
**Recuerda:** La evaluación es **INDIVIDUAL** y con **preguntas cruzadas**.

---

## 1. Reparto Exacto para 10 Minutos (Orden Lógico)

| Lámina | Tiempo | Acumulado | Expositor | Qué Muestra |
| :---: | :---: | :---: | :--- | :--- |
| **1. Portada** | 0:20 | 0:20 | Ignacio Sobarzo | Saludo y presentación |
| **2. Problema y Actores** | 0:50 | 1:10 | Ignacio Sobarzo | Problema, actores y corte 68 pts |
| **3. Requerimientos RF/RNF** | 1:00 | 2:10 | Ignacio Sobarzo | RF1–RF6 corregidos, prioridad y RNF (15%) |
| **4. Alcance y CRISP-DM** | 0:55 | 3:05 | Ignacio Sobarzo | Qué sí/no, supuestos y metodología (15%) |
| **5. Ética y Sesgos** | 0:55 | 4:00 | Felipe Espinoza | Sesgos, impactos y cómo los evitamos (10%) |
| **6. Costos en CLP** | 0:55 | 4:55 | Felipe Espinoza | Opción A ($2,45M) vs. Opción B ($8,1M) (10%) |
| **7. Matriz de Riesgos** | 0:55 | 5:50 | Felipe Espinoza | 4 categorías simples + Issue #14 (10%) |
| **8. Resultados del Modelo** | 1:00 | 6:50 | Diego Yañez | Gradient Boosting y peso de asistencia |
| **9. Demo en Vivo (Streamlit)** | 1:55 | 8:45 | Diego Yañez | **Demo real** en navegador + CSV + drift |
| **10. GitHub y Cierre** | 1:15 | **10:00** | Ignacio Sobarzo | Semáforo VERDE, 3 desviaciones y mejoras |

---

## 2. Qué Decir en Cada Lámina (En Español Claro y Fácil de Recordar)

### Lámina 1: Portada (0:20) — Ignacio Sobarzo
> "Buenas tardes profesor Michael Palomino. Somos **Ignacio Sobarzo, Diego Yañez y Felipe Espinoza**, y presentamos nuestro Examen Final Transversal: el **Sistema de Alerta Temprana para el Rendimiento en Matemáticas**, integrando requerimientos, alcance, factibilidad, resultados y las mejoras aplicadas durante el semestre."

### Lámina 2: Problema y Actores (0:50) — Ignacio Sobarzo
> "El problema es concreto: hoy el colegio detecta las bajas notas en matemáticas al cierre del semestre, cuando ya es tarde para nivelar. Nuestro objetivo fue anticipar quién necesita apoyo usando datos anónimos que el colegio ya registra.
>
> La solución está pensada para **Dirección** (define políticas), **UTP** (asigna cupos de tutoría), **docentes y Orientación** (acompañan sin sancionar), **TI** (opera el sistema) y cuidando siempre la privacidad de los **estudiantes**. Analizamos **10 millones de registros** sin datos vacíos, con promedio **75**, y fijamos el corte en **68 puntos** (el 25% más bajo) con un semáforo de 3 niveles."

### Lámina 3: Requerimientos Corregidos y Priorización (1:00) — Ignacio Sobarzo
> "En requerimientos aplicamos directamente su corrección anterior: sacamos las tareas del equipo —como limpiar datos o el análisis exploratorio— y dejamos en **RF1 a RF6** solo **lo que el sistema hace**, ordenados por prioridad.
>
> Como **obligatorios** están mostrar el ranking de factores (**RF1**), estimar riesgo alto, medio o bajo (**RF2**), explicar el resultado simulando mejoras (**RF3**) y generar recomendaciones (**RF5**). Como **importantes**, el dashboard por curso (**RF4**) y exportar la nómina a CSV/Excel (**RF6**). Las metas quedaron como **RNF**: logramos **43% menos error** (meta 10%), **91% de riesgo detectado** (meta 70%), **0% faltantes** y respuesta en **menos de un segundo**, todo validado con UTP."

### Lámina 4: Alcance y Metodología CRISP-DM (0:55) — Ignacio Sobarzo
> "Nuestro alcance incluyó el análisis de datos, el modelo explicable, la auditoría ética, el Dashboard y el script automático; y dejó **fuera** conectar al libro de clases digital, tomar decisiones automáticas o levantar nuevas encuestas.
>
> Trabajamos con restricciones claras: **10 semanas, presupuesto cero en licencias, 3 integrantes y la Ley 19.628**. Elegimos **CRISP-DM adaptado** frente a TDSP, Scrum y PMBOK porque es iterativo, liviano para 3 personas y fácil de explicar al colegio, sumándole control completo en GitHub. Le doy el pase a **Felipe**."

### Lámina 5: Ética y Sesgos (0:55) — Felipe Espinoza
> "Gracias Ignacio. En ética analizamos tres sesgos clave: el **socioeconómico** —porque en Chile hay una brecha histórica y el modelo podría predecir origen social—, posibles sesgos de **muestreo y medición**, y el riesgo **algorítmico** de etiquetar por escolaridad de los padres.
>
> Sus impactos más delicados serían discriminar indirectamente, generar el **efecto Pigmalión** —bajar expectativas docentes al etiquetar a un alumno— y exponer datos sensibles de menores. ¿Cómo los evitamos? Eliminamos género y etnia, trabajamos 100% anónimo bajo la **Ley 19.628 y la Ley 21.719**, comprobamos una brecha casi nula de **0,03 puntos** por escolaridad parental y garantizamos que **la decisión final siempre es del profesor**, nunca automática."

### Lámina 6: Costos en CLP y Alternativas (0:55) — Felipe Espinoza
> "En la evaluación financiera comparamos dos opciones en pesos chilenos para el primer año. La **Opción A (Local con software libre)** cuesta **\$2.450.000 CLP el Año 1**: \$0 en licencias con Python y Streamlit, \$350.000 en mejora de equipo local, \$1.800.000 en horas de desarrollo y \$300.000 anuales de mantención interna. La **Opción B (Plataforma comercial en la nube)** sube a **\$8.100.000 CLP el Año 1** entre desarrollo cloud, Power BI Pro y servidores.
>
> Elegimos la **Opción A** porque ahorra **más de \$5,6 millones el primer año (~70% menos)**, elimina pagos mensuales de licencias y entrega la misma precisión con automatización por lotes."

### Lámina 7: Matriz de Riesgos Simple (0:55) — Felipe Espinoza
> "Ordenamos los riesgos en las cuatro categorías principales. En nivel **Alto** quedó el **riesgo ético** de sesgo o mal uso punitivo, mitigado sacando género y etnia y dejando la decisión en manos del docente. En nivel **Medio** gestionamos el **riesgo técnico** —falta de bienestar emocional, volumen de 8 millones de filas y desgaste del modelo—, el **riesgo legal** de datos de menores —anonimización y `.gitignore`— y el **riesgo financiero** de sobrecostos —resuelto con software libre—.
>
> El riesgo de que faltara **bienestar emocional** sí ocurrió en la práctica, así que lo registramos en GitHub (**Issue #14**) y lo dejamos advertido en el Dashboard. Le doy el pase a **Diego** para ver el modelo y la demo en vivo."

### Lámina 8: Resultados del Modelo (1:00) — Diego Yañez
> "Gracias Felipe. Antes de modelar sacamos `GPA`, lectura y ciencias por **fuga de datos**, y género y etnia por **ética**, usando solo 9 señales disponibles desde el primer mes.
>
> En 500.000 estudiantes de prueba, **Gradient Boosting** redujo el error un **43%** frente al promedio simple, con un error habitual de solo **± 4,5 puntos**, cero sobreajuste (0,4% de brecha) y detectando al **91%** de los alumnos en riesgo real. El gran hallazgo es que **la asistencia a clases manda**, mientras el origen familiar casi no mueve la nota."

### Lámina 9: Demo en Vivo — Dashboard y Script Automático (1:55) — Diego Yañez
> "Ahora les mostramos el modelo funcionando **en vivo** en Streamlit *(cambiar al navegador con `http://localhost:8501`)*:
>
> 1. **Resumen Colegio:** Aquí Dirección y UTP ven el error habitual, el peso de la asistencia y el aviso ético de lo que la herramienta no hace.
> 2. **Simulador Individual:** Si bajamos la asistencia de este estudiante *(mover el slider a ~65%)*, el puntaje cae bajo 68 y el semáforo cambia al instante a rojo (**Incorporar a tutoría**), además de mostrar cuánto subiría si llega a 95% de asistencia.
> 3. **Curso Completo (CSV):** Aquí arrastramos `ejemplo_curso_demo.csv` *(subir archivo)*; en menos de un segundo evalúa a todo el curso, filtra a los prioritarios y permite descargar la nómina lista para UTP.
> 4. **Control automático (TI):** Tanto el Dashboard como el script CLI vigilan si el error sube más de **20% (drift)** al cargar notas reales para avisar a TI cuándo reentrenar.
>
> *(Volver a la PPT)* Cierra **Ignacio** con el control en GitHub y las conclusiones."

### Lámina 10: Control en GitHub, Desviaciones y Cierre (1:15) — Ignacio Sobarzo
> "Para cerrar, llevamos todo el seguimiento en **GitHub** con **4 Milestones y 14 Issues**, logrando semáforo **VERDE** y 100% de los entregables cerrados. Resolvimos tres desviaciones reales: **#12** (muestra validada de 500k por memoria RAM), **#13** (ordenar 3 notebooks en 2 oficiales) y **#14** (transparentar la falta de bienestar emocional).
>
> En conclusión, entregamos una solución precisa, ética y con **\$0 en licencias** que demuestra que cuidar la asistencia es la alerta más efectiva. Como próximos pasos proponemos: conectar la asistencia mensual del libro de clases, sumar una encuesta breve de bienestar con Orientación bajo la **Ley 21.719**, y hacer un piloto semestral con UTP. Muchas gracias, quedamos atentos a sus preguntas."

---

## 3. Banco Rápido de Preguntas Cruzadas (Los 3 Deben Saberlas)

1. **¿Por qué eligieron la Opción A (\$2,45M) en vez de la Opción B (\$8,1M)?**
   > Porque la Opción A usa software libre (Python, Streamlit, GitHub) con **\$0 en licencias**, ahorra **\$5,65 millones el primer año (~70% menos)** y cumple exactamente las mismas funciones para un colegio. La nube comercial solo conviene si se escala a una red grande de colegios.
2. **¿Qué es el efecto Pigmalión?**
   > Cuando etiquetar a un niño como "en riesgo" hace que el profesor espere menos de él y termine perjudicándolo. Lo evitamos dejando claro que el sistema es solo apoyo pedagógico y la decisión final siempre es del profesor.
3. **¿Qué riesgo de la matriz ocurrió en la realidad?**
   > Que el dataset no traía bienestar emocional (**Issue #14**). En vez de inventar datos, lo advertimos en el Dashboard y propusimos una encuesta futura bajo Ley 21.719.
4. **¿Por qué corrigieron los RF y RNF?**
   > Porque limpiar datos y hacer EDA son actividades del proyecto, no funciones del sistema; y las metas de error (10%) y detección (70%) son RNF de desempeño.
5. **¿De dónde salió el umbral de 68 puntos?**
   > Lo definimos nosotros con criterio UTP usando el **Percentil 25** de los datos (`68,25` pts) para priorizar al 25% con mayor necesidad de tutoría.
6. **¿Por qué ganó Gradient Boosting si casi empata con Regresión Lineal?**
   > Porque la relación entre asistencia y nota es casi lineal; Gradient Boosting ganó en todas las métricas sin sobreajuste (0,4% de brecha) y soporta mejor futuras variables complejas como bienestar emocional.
7. **¿Por qué sacaron GPA, lectura y ciencias?**
   > Por **fuga de datos**: se conocen al final del semestre, no a mitad de año.
8. **¿Cómo saben si el modelo empieza a fallar el próximo año?**
   > Por el monitoreo de **drift**: si al cargar notas reales el error RMSE sube más de **20%**, el sistema alerta a TI para reentrenar.
