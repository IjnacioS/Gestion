# Guion de Defensa — Examen Final Transversal (EFT) SCY1102

**Proyecto:** Caso 1 — Sistema de Alerta Temprana para el Rendimiento Académico en Matemáticas  
**Asignatura:** SCY1102 Gestión de Proyectos de Datos (Duoc UC — 40% de la nota final)  
**Docente:** Michael Palomino B.  
**Equipo Expositor:** Ignacio Sobarzo · Diego Yañez · Felipe Espinoza  
**Duración Total:** 10 minutos exactos (calibrado a ~130 palabras por minuto)  
**Presentación:** `docs/entregables/Presentacion_EFT_Caso1_Matematicas.pptx` (12 láminas)  
**Atención:** La evaluación es **INDIVIDUAL** y con **PREGUNTAS CRUZADAS** (los 3 deben dominar todas las láminas).

---

## 1. Reparto Exacto para 10 Minutos (Lámina por Lámina)

| Lámina | Tiempo | Acumulado | Expositor | Indicador EFT que Cubre |
| :---: | :---: | :---: | :--- | :--- |
| **1. Portada** | 0:20 | 0:20 | Ignacio Sobarzo | Apertura |
| **2. Resumen y Actores** | 0:45 | 1:05 | Ignacio Sobarzo | Resumen del proyecto |
| **3. Sesgos e Impactos Éticos** | 0:55 | 2:00 | Ignacio Sobarzo | **Indicador 1 (10%)** |
| **4. Evaluación Financiera** | 0:55 | 2:55 | Ignacio Sobarzo | **Indicador 2 (10%)** |
| **5. Matriz de Riesgos** | 0:55 | 3:50 | Felipe Espinoza | **Indicador 3 (10%)** |
| **6. Requerimientos RF/RNF** | 0:55 | 4:45 | Felipe Espinoza | **Indicador 4 (15%)** |
| **7. Alcance y Metodología** | 0:50 | 5:35 | Felipe Espinoza | **Indicador 5 (15%)** |
| **8. Resultados del Modelo** | 0:55 | 6:30 | Diego Yañez | **Indicadores 6 y 7** |
| **9. Demo Dashboard y CLI** | 1:15 | 7:45 | Diego Yañez | **Indicador 7 (20%)** |
| **10. Control GitHub y Desviaciones** | 0:50 | 8:35 | Diego Yañez | **Indicadores 6 y 7** |
| **11. Evolución por Retroalimentación** | 0:45 | 9:20 | Ignacio Sobarzo | **Indicador 6 (20%)** |
| **12. Conclusiones y Mejoras** | 0:40 | **10:00** | Ignacio Sobarzo | **Indicador 7 (20%)** |

---

## 2. Libreto Completo Diapositiva por Diapositiva

### Lámina 1: Portada (0:20) — Ignacio Sobarzo
> "Buenas tardes profesor Michael Palomino. Somos **Ignacio Sobarzo, Diego Yañez y Felipe Espinoza**, y hoy presentamos nuestro Examen Final Transversal de **Gestión de Proyectos de Datos**: el **Sistema de Alerta Temprana para el Rendimiento en Matemáticas**, integrando la factibilidad, la planificación, la ejecución técnica y todas las mejoras incorporadas tras su retroalimentación durante el semestre."

### Lámina 2: Resumen del Proyecto (0:45) — Ignacio Sobarzo
> "El problema que abordamos es que el colegio detecta el bajo rendimiento en matemáticas recién al cerrar el semestre, cuando ya es tarde para nivelar. Nuestro objetivo fue anticipar qué estudiantes necesitan apoyo usando datos anónimos que el colegio ya registra.
>
> Diseñamos la solución para seis actores: **Dirección** como sponsor, **UTP** como contraparte, **docentes y Orientación** como usuarios, **TI** como soporte, y resguardando siempre a **estudiantes y apoderados**. Auditamos **10 millones de registros** sin datos faltantes, con promedio **75 de 100**, y acordamos priorizar al **25% más vulnerable** fijando el corte en **68 puntos** (Percentil 25), clasificados en 3 niveles de riesgo."

### Lámina 3: Análisis de Sesgos e Impactos Éticos (0:55) — Ignacio Sobarzo
> "En la factibilidad ética de EP1 identificamos cuatro sesgos críticos: primero, el **sesgo histórico y socioeconómico**, ya que en Chile la brecha SIMCE entre NSE bajo y alto llega a 71–96 puntos y el modelo podría terminar prediciendo origen social; segundo, sesgo de **muestreo** si faltan alumnos con deserción; tercero, sesgo de **medición** por autorreporte; y cuarto, sesgo **algorítmico**.
>
> Sus impactos más graves eran la discriminación indirecta, el **efecto Pigmalión negativo** al etiquetar alumnos y el manejo de datos sensibles de menores. ¿Cómo los mitigamos en la implementación real? Eliminamos género y etnia, trabajamos 100% anónimo cumpliendo la **Ley 19.628** y la **Ley 21.719** que rige desde diciembre de 2026, verificamos una brecha de equidad de apenas **0,03 puntos** por escolaridad parental y garantizamos un enfoque **Human-in-the-Loop** con el aviso explícito de lo que el sistema no hace."

### Lámina 4: Evaluación Financiera y Costo–Beneficio (0:55) — Ignacio Sobarzo
> "En la evaluación financiera comparamos dos alternativas con CapEx y OpEx. La **Alternativa 1 (Local y Open Source)** requiere **$3.800 dólares de CapEx** —800 en upgrade de hardware y 3.000 en 120 a 150 horas de desarrollo— más **$500 dólares anuales de OpEx**, sumando **$4.300 dólares el Año 1** con cero costo en licencias. La **Alternativa 2 (Cloud e IA escalable)** sube a **$7.000 de CapEx** y **$5.500 anuales de OpEx** entre nube AWS/GCP, Power BI Pro y APIs de IA, totalizando **$12.500 dólares el Año 1**.
>
> En EP1 proyectamos la Alternativa 2 pensando en escalamiento con IA generativa, pero ante la restricción de presupuesto cero del colegio, en la ejecución implementamos la **Alternativa 1 con Python, Streamlit y GitHub**, logrando igual automatización por lotes y ahorrando **$8.200 dólares en el primer año**. Le doy el pase a **Felipe**."

### Lámina 5: Matriz de Riesgos y Mitigación (0:55) — Felipe Espinoza
> "Gracias Ignacio. Consolidamos los riesgos de EP1 y EP3 en esta matriz que cubre las cuatro categorías exigidas más el frente operativo, con probabilidad, impacto y mitigación real.
>
> En nivel **Alto** quedaron el **riesgo ético (R2)** de sesgo socioeconómico —mitigado excluyendo variables sensibles y auditando equidad— y el **riesgo operativo (R3/R5)** de resistencia docente o uso punitivo —mitigado con un dashboard en lenguaje simple y decisión siempre humana—. En nivel **Medio** gestionamos los **riesgos técnicos** (falta de bienestar emocional R4, volumen de 8M de filas y drift), el **riesgo legal** de datos de menores (anonimización y `.gitignore`) y el **riesgo financiero** de sobrecostos cloud. Destaco que cuando **R4 se materializó en el EDA**, activamos su contingencia en GitHub como el **Issue #14**."

### Lámina 6: Requerimientos Corregidos, Priorización y Validación (0:55) — Felipe Espinoza
> "Uno de los aprendizajes más importantes del semestre vino de su corrección docente sobre los requerimientos. Antes mezclábamos actividades del equipo, como limpiar datos o hacer el EDA, con requerimientos funcionales.
>
> Hoy nuestros **RF1 a RF6** describen estrictamente **qué hace el sistema**, priorizados con **MoSCoW**: como **Must** están el ranking de factores (**RF1**), la estimación de riesgo alto/medio/bajo (**RF2**), la explicación y simulación de mejoras (**RF3**) y las recomendaciones (**RF5**); y como **Should**, el dashboard con filtros por curso (**RF4**) y la exportación a CSV/Excel (**RF6**). Las metas pasaron a **RNF**: logramos **43% menos error** (meta 10%), **91% de detección de alumnos en riesgo** (meta 70%), **0% faltantes** y respuesta en **menos de un segundo**, todo validado con los objetivos de UTP."

### Lámina 7: Alcance, Supuestos, Restricciones y Metodología (0:50) — Felipe Espinoza
> "Nuestro alcance incluyó el análisis de los 10 millones de registros, modelos explicables, auditoría ética, Dashboard, script automático e informe; y dejó explícitamente **fuera** conectar al libro de clases digital, tomar decisiones automáticas o levantar nuevas encuestas.
>
> Trabajamos bajo supuestos claros —datos anónimos usables y corte de 68 puntos validado con UTP— y restricciones estrictas: **10 semanas, presupuesto cero, 3 integrantes a tiempo parcial y Ley 19.628**. Elegimos **CRISP-DM adaptado** frente a TDSP, Scrum y PMBOK porque es iterativo, liviano para 3 personas y claro para el colegio, sumándole control de riesgos, auditoría ética y gestión completa en GitHub. Le doy el pase a **Diego**."

### Lámina 8: Resultados del Modelo (0:55) — Diego Yañez
> "Gracias Felipe. En la ejecución técnica eliminamos el promedio general (`GPA`), lectura y ciencias por **fuga de datos**, y género y etnia por **ética**, quedándonos con 9 señales disponibles desde el primer mes.
>
> Comparando en 500.000 estudiantes de prueba nunca vistos, **Gradient Boosting** superó ampliamente a la línea base: bajó el error RMSE un **43%** (de 9,95 a 5,69), logró un error habitual de solo **± 4,5 puntos**, detectó al **91%** de los alumnos realmente bajo 68 puntos y mostró cero sobreajuste (solo 0,4% de brecha entre entrenamiento y validación). Además, confirmó que **la asistencia a clases manda** (+6,65 puntos de impacto al quitarla), mientras el origen familiar cambia el promedio en apenas **0,03 puntos**."

### Lámina 9: Solución Funcional — Dashboard y Script CLI (1:15) — Diego Yañez
> "Todo esto quedó operativo en dos herramientas reales de costo cero: el **Dashboard en Streamlit** y el **script por lotes para TI**.
>
> *(Mostrar captura o cambiar brevemente a Streamlit en vivo si hay tiempo)* En la Pestaña 1, Dirección y UTP ven el resumen ejecutivo, el peso de la asistencia y el aviso ético. En la Pestaña 2, el **Simulador** calcula la nota de 0 a 100 con los 3 niveles de riesgo y muestra cuánto subiría la nota si el estudiante llega a 95% de asistencia. En la Pestaña 3, UTP sube la nómina CSV de un curso, filtra prioritarios y descarga la lista en menos de un segundo. Y tanto el Dashboard como el script CLI vigilan automáticamente si hay **drift**: si al llegar las notas reales el error sube más de **20%**, avisan a TI para reentrenar."

### Lámina 10: Control del Proyecto en GitHub y Desviaciones (0:50) — Diego Yañez
> "Llevamos todo el monitoreo y control en **GitHub** con **4 Milestones** alineados a CRISP-DM y **14 Issues** trazables, cerrando con semáforo **VERDE** y el 100% de los entregables listos.
>
> Registramos y cerramos **tres desviaciones reales**: el **Issue #12**, donde 8 millones de filas saturaban la RAM y validamos una muestra de 500.000 con curva de aprendizaje reduciendo 90% el tiempo sin perder precisión; el **Issue #13**, donde consolidamos 3 notebooks duplicados en 2 oficiales limpios; y el **Issue #14**, donde confirmamos la ausencia de bienestar emocional prevista en el Riesgo R4 y transparentamos ese límite en la herramienta. Cierra **Ignacio**."

### Lámina 11: Evolución por Retroalimentación Docente (0:45) — Ignacio Sobarzo
> "En esta tabla resumimos cómo evolucionó nuestro proyecto durante el semestre incorporando cada retroalimentación: corregimos la separación entre **RF, RNF y actividades**; ajustamos la arquitectura desde la opción cloud costosa hacia un **stack Open Source automatizado** ahorrando $8.200 dólares; cambiamos clasificación arbitraria por **regresión continua + 3 niveles sobre el Percentil 25**; llevamos toda la trazabilidad real a **GitHub**; y manejamos la brecha de bienestar emocional con transparencia ética sin inventar datos."

### Lámina 12: Conclusiones y Propuestas de Mejora (0:40) — Ignacio Sobarzo
> "En conclusión, entregamos una solución precisa, ética y gratuita en licencias que demuestra que vigilar la asistencia desde el primer mes es la palanca más efectiva para apoyar a los estudiantes sin discriminar por origen.
>
> Como **propuestas de mejora** para pasar a producción sugerimos tres pasos: primero, automatizar la exportación mensual de asistencia desde el libro de clases digital; segundo, diseñar junto a Orientación una encuesta breve de bienestar emocional con consentimiento bajo la **Ley 21.719**; y tercero, evaluar en un piloto semestral con UTP cuántos estudiantes en alerta logran superar los 68 puntos tras la tutoría. Muchas gracias, quedamos atentos a sus preguntas."

---

## 3. Banco de 15 Preguntas Cruzadas del Examen EFT (Los 3 Deben Dominarlas)

### Bloque 1: Ética y Sesgos (Indicador 1)
1. **¿Qué es el efecto Pigmalión negativo y cómo lo evitaron?**
   > Si etiquetamos a un niño como "en riesgo", el profe inconscientemente puede esperar menos de él y perjudicarlo. Lo evitamos usando el sistema solo como **apoyo formativo (Human-in-the-Loop)**, con alertas de acompañamiento (*Incorporar a tutoría*), nunca sanciones ni etiquetas públicas.
2. **¿Por qué mencionan la Ley 19.628 y la Ley 21.719?**
   > La **Ley 19.628** es la ley vigente de protección de datos personales en Chile y la **Ley 21.719** es su reforma moderna (vigente desde diciembre de 2026), que exige consentimiento informado y resguardo reforzado para datos sensibles de menores, como sería una futura encuesta de bienestar emocional.
3. **¿Cómo comprobaron que el modelo no tiene sesgo socioeconómico?**
   > Sacamos género y etnia del entrenamiento y medimos la diferencia de error del modelo entre estudiantes con padres de distinta escolaridad: la brecha fue de apenas **0,03 puntos** (muy por debajo del límite ético de 10 puntos).

### Bloque 2: Finanzas (Indicador 2)
4. **¿Qué diferencia hay entre CapEx y OpEx en su evaluación financiera?**
   > **CapEx** es la inversión inicial única (hardware y desarrollo inicial: $3.800 en Alt. 1 vs. $7.000 en Alt. 2). **OpEx** es el gasto recurrente cada año (mantenimiento, nube, licencias y APIs: $500/año en Alt. 1 vs. $5.500/año en Alt. 2).
5. **Si en EP1 recomendaron la Alternativa 2 (Cloud), ¿por qué terminaron implementando la Alternativa 1 (Open Source)?**
   > Porque en EP3 se fijó la restricción de **presupuesto cero** para el piloto del colegio. Con Python, Streamlit y GitHub logramos **$0 en licencias**, ahorramos **$8.200 USD el Año 1** y además resolvimos la automatización que le faltaba a la Alt. 1 mediante nuestro script por lotes. La Alt. 2 sigue siendo válida si el colegio escala a una red completa de establecimientos.

### Bloque 3: Riesgos (Indicador 3)
6. **¿Cuáles fueron los riesgos de nivel ALTO en su matriz y cómo se mitigaron?**
   > El **riesgo ético (R2: sesgo socioeconómico)** —mitigado excluyendo variables sensibles y auditando equidad— y el **riesgo operativo (R3/R5: resistencia docente o mal uso punitivo)** —mitigado con un dashboard en lenguaje claro y decisión siempre en manos del docente—.
7. **¿Qué riesgo planificado se materializó en la realidad?**
   > El **Riesgo R4 de EP3** (que el dataset no trajera bienestar emocional). Al confirmarlo en el EDA, activamos su contingencia en GitHub (**Issue #14**): transparentamos el límite en el Dashboard e Informe y propusimos una encuesta breve para la siguiente fase.

### Bloque 4: Requerimientos y Alcance (Indicadores 4 y 5)
8. **¿Cuál es la diferencia exacta entre un RF, un RNF y una actividad del proyecto?**
   > Una **actividad** es algo que hace el equipo (limpiar datos, hacer EDA). Un **RF** es una función que **el sistema hace** (mostrar ranking, estimar riesgo, exportar CSV). Un **RNF** es **cómo** se comporta el sistema (43% menos error, < 5% faltantes, < 5 segundos de respuesta, privacidad, equidad).
9. **¿Qué significa priorizar con MoSCoW y qué quedó en *Won't*?**
   > MoSCoW ordena en *Must* (obligatorio), *Should* (importante), *Could* (deseable) y *Won't* (fuera por ahora). En *Won't* dejamos conectar el modelo directo al libro de clases y tomar decisiones automáticas sobre alumnos, por falta de tiempo y por riesgo ético.
10. **¿Por qué eligieron CRISP-DM y no Scrum, PMBOK o TDSP?**
    > TDSP y PMBOK son muy pesados y formales para 3 personas en 10 semanas; Scrum está pensado para software puro y aquí el foco es explorar y modelar datos. **CRISP-DM adaptado** es iterativo, liviano y fácil de explicar al colegio, y lo complementamos con control de riesgos PMBOK y gestión en GitHub.

### Bloque 5: Técnica, Modelo y Control (Indicadores 6 y 7)
11. **¿Por qué ganó Gradient Boosting si casi empató con Regresión Lineal (5,694 vs 5,695)?**
    > Casi empatan porque la relación entre asistencia y nota es casi una línea recta. Elegimos Gradient Boosting porque ganó en todas las métricas de Test sin sobreajuste (0,4% de brecha) y porque está mejor preparado para absorber relaciones no lineales cuando el colegio sume nuevas variables como bienestar emocional.
12. **¿De dónde salió el umbral de 68 puntos y quién lo definió?**
    > Lo definimos **nosotros como regla de negocio para UTP** usando el **Percentil 25** de los datos reales (`68,25` pts), que separa al 25% de alumnos con mayor prioridad para asignar cupos limitados de tutoría.
13. **¿Cómo comprobaron el RNF de detectar al menos 70% de alumnos en riesgo?**
    > Probamos el modelo en 200.000 estudiantes de Test: solo con el nivel rojo (*Incorporar a tutoría*) detecta 61%, y sumando el nivel amarillo (*Hacer seguimiento*) detecta el **91%** de los alumnos que realmente sacan bajo 68 puntos, superando holgadamente el 70%.
14. **¿Por qué sacaron GPA, Lectura y Ciencias si mejoraban la predicción?**
    > Por **fuga de datos (*data leakage*)**: esas notas se conocen recién al final del semestre, al mismo tiempo que matemáticas, así que no existen a mitad de año cuando UTP necesita la alerta temprana.
15. **¿Cómo detecta TI si el modelo deja de funcionar bien el próximo año?**
    > Tanto el script automático como la Pestaña 3 del Dashboard incluyen **monitoreo de drift**: cuando se cargan las notas reales (`TestScore_Math`), si el error RMSE sube más de un **20%** sobre la referencia (`5,70`), el sistema emite una alerta roja para reentrenar el modelo.
