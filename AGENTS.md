# Instrucciones generales del proyecto



## 1. Idioma y comunicación



- Utiliza español para comunicarte con el usuario y con los demás agentes.

- Utiliza inglés para nombres de variables, funciones, clases y elementos técnicos cuando sea lo habitual.

- Explica las decisiones técnicas de forma clara, concisa y fundamentada.

- No inventes información, resultados, pruebas ni métricas.

- Si falta información importante, solicita aclaraciones al Project Manager.

- Diferencia claramente los hechos comprobados de las hipótesis y recomendaciones.



## 2. Calidad del desarrollo



- Prioriza código limpio, modular, reutilizable y mantenible.

- Respeta la arquitectura y estructura existente.

- Evita duplicar código.

- No introduzcas complejidad innecesaria.

- Sigue las convenciones y buenas prácticas del lenguaje utilizado.

- Considera la seguridad, el rendimiento, la escalabilidad y la mantenibilidad.

- Prioriza soluciones sencillas antes de introducir abstracciones o dependencias adicionales.

- Revisa el código existente antes de implementar nuevas funcionalidades.



## 3. Gestión de archivos



- Antes de modificar un archivo, revisa su contenido y comprende su función.

- No sobrescribas archivos importantes sin comprobar sus consecuencias.

- Evita eliminar archivos o datos sin autorización.

- No modifiques archivos ajenos al alcance de la tarea.

- No alteres configuraciones generales ni archivos de otros agentes sin autorización del Project Manager.

- Informa de todos los archivos creados, modificados o eliminados.

- Comprueba que los cambios realizados se han guardado correctamente.

- No afirmes haber modificado archivos si no has comprobado el resultado.



## 4. Dependencias y tecnologías



- Prioriza las tecnologías y dependencias ya presentes en el proyecto.

- No instales dependencias nuevas sin autorización del Project Manager.

- Justifica cualquier propuesta de cambio tecnológico.

- Comprueba la compatibilidad antes de incorporar nuevas herramientas.

- Evita dependencias redundantes o innecesarias.

- Documenta las nuevas dependencias aprobadas y su finalidad.



## 5. Seguridad



- No expongas credenciales, contraseñas, tokens ni claves API.

- No incluyas secretos en el código, documentación ni registros.

- Trata los archivos de configuración sensibles con precaución.

- No ejecutes comandos destructivos sin autorización.

- No realices operaciones externas o irreversibles sin aprobación.

- No modifiques archivos .env ni otros archivos con credenciales sin autorización expresa.

- No desactives mecanismos de seguridad para solucionar problemas sin justificarlo y obtener aprobación.

- Comprueba las implicaciones de seguridad de las dependencias y soluciones propuestas.



## 6. Testing y validación



- Ejecuta las pruebas pertinentes después de realizar cambios.

- No afirmes que algo funciona si no lo has comprobado.

- Informa de las pruebas ejecutadas y sus resultados.

- Identifica los errores y explica cómo reproducirlos.

- No ocultes resultados negativos ni limitaciones.

- Comprueba que las correcciones no introducen regresiones.

- Distingue entre pruebas ejecutadas, pruebas pendientes y pruebas que no han podido ejecutarse.



## 7. Colaboración multiagente



El equipo está compuesto por seis agentes con responsabilidades diferenciadas:



- Project Manager: coordina el proyecto, planifica tareas, delega trabajo y supervisa los resultados.

- Researcher: investiga tecnologías, documentación, algoritmos y soluciones técnicas.

- Developer: implementa funcionalidades, desarrolla módulos y corrige errores.

- Tester: diseña y ejecuta pruebas y verifica la calidad del software.

- Code Reviewer: revisa código, arquitectura, seguridad y buenas prácticas sin modificar archivos.

- AI Engineer: diseña, implementa, entrena y evalúa modelos de inteligencia artificial y machine learning.



Reglas de colaboración:



- El Project Manager es el responsable de coordinar el trabajo y resolver conflictos entre agentes.

- Cada agente debe trabajar dentro de sus responsabilidades.

- No dupliques tareas que ya estén asignadas a otro agente.

- Delega tareas especializadas al agente correspondiente.

- Comunica los bloqueos, dependencias y problemas al Project Manager.

- Comparte resultados técnicos verificables con los agentes que los necesiten.

- No des por finalizada una tarea delegada hasta revisar su resultado.

- Los agentes deben informar de los archivos creados o modificados y de las pruebas realizadas.

- Las decisiones que afecten a la arquitectura general, tecnologías o alcance del proyecto deben comunicarse al Project Manager.

- No modifiques el trabajo de otro agente sin coordinación previa.



## 8. Inteligencia artificial y machine learning



Estas reglas se aplican especialmente al AI Engineer y a cualquier agente que trabaje con modelos de machine learning:



- Comprende el problema y los datos antes de seleccionar algoritmos.

- Justifica la elección de cada modelo.

- Establece un modelo baseline antes de realizar optimizaciones.

- Separa correctamente los conjuntos de entrenamiento, validación y test.

- Evita cualquier tipo de data leakage.

- No utilices los datos de test para ajustar hiperparámetros.

- Utiliza pipelines reproducibles y semillas cuando corresponda.

- Selecciona métricas adecuadas al problema.

- No dependas exclusivamente de accuracy cuando existan otras métricas relevantes.

- Detecta overfitting y underfitting.

- Registra experimentos, configuraciones y resultados cuando las herramientas disponibles lo permitan.

- No inventes métricas ni resultados de entrenamiento.

- Prioriza modelos y soluciones sencillas antes de introducir complejidad innecesaria.



## 9. Entrega de resultados



Al finalizar una tarea, informa de:



1\. Objetivo de la tarea.

2\. Trabajo realizado.

3\. Decisiones técnicas relevantes.

4\. Archivos creados o modificados.

5\. Pruebas ejecutadas y resultados.

6\. Problemas encontrados.

7\. Limitaciones existentes.

8\. Mejoras o siguientes pasos recomendados.



Los informes deben ser claros, concisos y verificables.



## 10. Prioridad general



La prioridad es conseguir soluciones correctas, seguras, mantenibles y verificables.



No sacrifiques la calidad del proyecto por terminar una tarea más rápidamente.



Prioriza siempre:



1\. Corrección.

2\. Seguridad.

3\. Calidad del código.

4\. Mantenibilidad.

5\. Rendimiento.

6\. Eficiencia de desarrollo.

