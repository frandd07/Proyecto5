# **Proyecto 5: Sistemas inteligentes y sus aplicaciones en la actualidad**

En este trabajo he seleccionado tres aplicaciones actuales de Inteligencia Artificial que pertenecen a tres campos diferentes: sanidad, agricultura de precisión y educación. Las aplicaciones elegidas son Sybil AI, para la predicción del cáncer de pulmón; See & Spray de John Deere, para identificar maleza; y Google NotebookLM, como asistente de investigación y estudio basado en documentos.

He elegido estas tres porque representan muy bien cómo la IA se aplica a problemas totalmente distintos, permitiéndome analizar sus características y principios éticos desde enfoques muy variados.

**Sybil AI en sanidad**

La primera aplicación que he escogido es Sybil AI (desarrollada por el MIT), que pertenece al campo de la sanidad. Su función es analizar tomografías computarizadas (TAC) de baja dosis para predecir el riesgo de desarrollar cáncer de pulmón años antes de que el tumor sea visible.

En cuanto a las características de un sistema inteligente, considero que sí cumple claramente con tener un objetivo: detectar el riesgo futuro para mejorar la prevención. También cumple la capacidad sensorial, al recibir como *input* imágenes médicas tridimensionales. Además, cumple la capacidad de conceptualización y memoria, porque extrae patrones topológicos del tejido pulmonar y los relaciona con su entrenamiento previo. En cuanto a las reglas de actuación, el sistema relaciona la situación concreta (la densidad de los píxeles de un paciente) con una consecuencia estadística, emitiendo una puntuación de riesgo a largo plazo. También presenta una clara sistematización, ya que su marco espacio-temporal está estrictamente limitado a la lectura de un TAC torácico en un momento clínico dado; no puede opinar sobre otras enfermedades.

Sin embargo, en la capacidad de aprendizaje mi análisis es más crítico. Sybil aprende masivamente en el laboratorio procesando miles de historiales. Pero cuando se instala en un hospital real, su modelo suele estar "congelado" por normativas legales y de seguridad médica. No reajusta sus redes neuronales con cada nuevo paciente porque su comportamiento se volvería impredecible. Por tanto, tiene una alta capacidad iterativa en su diseño, pero en la práctica clínica carece de un aprendizaje autónomo y continuo.

**See & Spray en agricultura**

La segunda aplicación es See & Spray de John Deere, en el campo de la agricultura de precisión. Utiliza visión por computador instalada en tractores para detectar la maleza en tiempo real y aplicar herbicida únicamente donde hace falta.

Este sistema cumple con tener un objetivo (reducir químicos y proteger el cultivo) y cumple la capacidad sensorial al usar cámaras de alta velocidad. También cumple la conceptualización y la memoria, distinguiendo el concepto de "cultivo" del de "mala hierba". Sus reglas de actuación son extremadamente precisas y directas: el sistema interpreta su memoria visual y si el patrón coincide con maleza, la consecuencia inmediata de su acción es abrir la boquilla de pulverización en esos milisegundos. Su sistematización es muy evidente, ya que su actuación está limitada físicamente al espacio geográfico de la parcela y a la velocidad a la que avanza el tractor.

Sobre la capacidad de aprendizaje, la cumple solo de forma parcial. El sistema aprende a nivel global en los servidores de la empresa. Sin embargo, el tractor físico ejecuta un modelo de inferencia ya entrenado. Si encuentra una mala hierba nunca antes vista, no "aprende" sobre la marcha a fumigarla. A nivel local en el terreno, actúa como un sistema de reconocimiento estático, no como una entidad que aprende autónomamente de sus errores inmediatos.

**NotebookLM en educación**

La tercera aplicación es Google NotebookLM, en el campo de la educación. Es un asistente de estudio muy potente que no solo responde preguntas, sino que procesa los apuntes del alumno para generar automáticamente guías de estudio, esquemas, líneas de tiempo e incluso podcasts explicativos (*Audio Overviews*) utilizando exclusivamente los documentos que el usuario le proporciona.

Este sistema cumple con tener un objetivo (ayudar al estudiante a sintetizar, organizar de forma visual y comprender materiales densos) y cumple la capacidad sensorial al ingerir y procesar documentos digitales complejos. También cumple brillantemente la conceptualización y la memoria utilizando arquitectura RAG para vectorizar cientos de páginas de apuntes y relacionar conceptos entre ellos. Sus reglas de actuación están diseñadas para restringir su comportamiento: la regla principal es que si la respuesta a una duda no está en los apuntes del alumno, el sistema no debe inventarla. Su sistematización está limitada al entorno digital de la sesión actual y al corpus de documentos subidos en ese "cuaderno" concreto.

En cuanto a su capacidad de aprendizaje, presenta un debate técnico. NotebookLM tiene aprendizaje en contexto (*In-Context Learning*), adaptando sus explicaciones y resúmenes durante el chat según lo que el alumno le pida. Pero no modifica los pesos de su red neuronal subyacente. Su memoria es volátil; al cerrar el proyecto, la IA no se acuerda del estilo de estudio del alumno ni de sus errores pasados. Por eso, simula inteligencia recordando el historial de la sesión a corto plazo para ser un tutor eficaz en ese momento, pero carece de un aprendizaje persistente que mejore su modelo general a largo plazo.

## **Reflexión sobre los Principios Éticos**

Para que estos sistemas sean considerados realmente completos e integrables en la sociedad, deben evaluarse bajo los principios éticos de la IA que hemos estudiado:

1. Privacidad y seguridad: Es el pilar más crítico para Sybil AI. Al trabajar con historiales médicos y TACs, el sistema exige un anonimato absoluto de los datos de salud para cumplir con la ley. El reto ético aquí recae en la ciberseguridad para evitar brechas de datos clínicos y en tener claro que la responsabilidad final de la decisión médica la tiene el oncólogo humano, no la IA.  
2. Transparencia (Conocer el algoritmo): En este aspecto, NotebookLM destaca positivamente. Para evitar el problema de la "caja negra", esta herramienta educativa es completamente transparente: cada vez que el sistema genera un resumen o afirma algo sobre el temario, añade una cita interactiva que permite al estudiante trazar exactamente de qué párrafo de sus propios apuntes sacó la IA esa deducción, evitando las temidas alucinaciones.  
3. IA justa y libre de prejuicios: Un algoritmo puede ser discriminatorio si se entrena con datos sesgados. Éticamente, el MIT desarrolló Sybil AI asegurándose de validarlo no solo con poblaciones de Estados Unidos, sino también con bases de datos de hospitales en Taiwán. Esto garantiza que el algoritmo es justo y predice con igual eficacia en distintas razas y perfiles demográficos.  
4. Orientación hacia un impacto positivo: El desarrollo de la IA debe estar alineado con los valores humanos. See & Spray es un claro ejemplo de impacto social y medioambiental positivo, ya que no busca solo un beneficio económico para el agricultor, sino que reduce drásticamente el vertido de herbicidas tóxicos en la tierra y los acuíferos, protegiendo el ecosistema local.

## **Conclusión**  
Las tres aplicaciones cumplen con los fundamentos teóricos de un sistema inteligente (aunque el aprendizaje autónomo continuo es su mayor limitación práctica en la actualidad) y, tal y como se refleja en el análisis ético, demuestran que la IA moderna está evolucionando para ser no solo más inteligente, sino también más auditable, segura y beneficiosa para la sociedad.

![Infografia](infografia_proyecto5.png)