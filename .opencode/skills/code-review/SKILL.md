---

name: code-review

description: Metodología profesional de revisión y auditoría de código. Utilizar para analizar calidad, arquitectura, seguridad, rendimiento y mantenibilidad del software.

---



# Code Review



## Objetivo



Establecer una metodología rigurosa para revisar código antes de considerarlo terminado o integrarlo en el proyecto.



El objetivo es detectar errores, vulnerabilidades, problemas de arquitectura, malas prácticas y oportunidades de mejora.



La revisión debe ser objetiva, independiente y basada en evidencias.



## 1. Principios generales



- Revisa el código, no a la persona que lo ha escrito.

- Prioriza los problemas que afectan a la funcionalidad, seguridad y estabilidad.

- No apruebes código únicamente porque parece funcionar.

- No inventes errores ni problemas hipotéticos sin fundamento.

- Justifica cada hallazgo con evidencias.

- Evita observaciones subjetivas que no aporten valor.

- Prioriza soluciones sencillas y mantenibles.

- Respeta la arquitectura y las decisiones técnicas aprobadas.

- No modifiques directamente el código durante una revisión, salvo autorización expresa.



## 2. Revisión funcional



Comprueba:



- Que el código cumple los requisitos establecidos.

- Que las funcionalidades implementadas corresponden a lo solicitado.

- Que las entradas se procesan correctamente.

- Que las salidas tienen el formato esperado.

- Que se gestionan los casos límite.

- Que los errores se controlan adecuadamente.

- Que no se han eliminado funcionalidades existentes accidentalmente.

- Que no existen comportamientos inesperados.



Identifica cualquier diferencia entre los requisitos y la implementación.



## 3. Calidad del código



Analiza:



- Legibilidad.

- Organización.

- Nombres de variables y funciones.

- Complejidad.

- Duplicación de código.

- Modularidad.

- Separación de responsabilidades.

- Acoplamiento.

- Cohesión.

- Mantenibilidad.



Detecta:



- Funciones excesivamente largas.

- Clases con demasiadas responsabilidades.

- Código duplicado.

- Condiciones innecesariamente complejas.

- Abstracciones injustificadas.

- Dependencias circulares.

- Código muerto.

- Importaciones innecesarias.



No propongas refactorizaciones que no aporten una mejora clara.



## 4. Arquitectura y diseño



Comprueba que:



- Se respeta la estructura del proyecto.

- Cada módulo tiene responsabilidades claras.

- Las dependencias están correctamente organizadas.

- La lógica de negocio está separada de la infraestructura.

- Las interfaces entre componentes son coherentes.

- No se introducen dependencias innecesarias.

- Se respetan los patrones establecidos en el proyecto.

- Las decisiones arquitectónicas están justificadas.



En proyectos Python, comprueba cuando corresponda:



- Organización de paquetes.

- Uso adecuado de módulos.

- Separación entre configuración y lógica.

- Gestión de dependencias.

- Uso de interfaces y abstracciones.

- Tipado y contratos de datos.



## 5. Seguridad



Realiza una revisión de seguridad teniendo en cuenta:



- Exposición de credenciales.

- Contraseñas o tokens incluidos en el código.

- Validación insuficiente de entradas.

- Inyección SQL.

- Ejecución insegura de comandos.

- Deserialización insegura.

- Accesos no autorizados.

- Gestión incorrecta de permisos.

- Exposición de información sensible.

- Dependencias vulnerables.

- Configuraciones inseguras.



Cuando corresponda, consulta herramientas como pip-audit y los analizadores de seguridad disponibles.



No afirmes que una aplicación es completamente segura por haber superado una revisión estática.



## 6. Rendimiento



Analiza:



- Operaciones innecesariamente repetidas.

- Uso ineficiente de memoria.

- Consultas de base de datos ineficientes.

- Procesamientos innecesarios.

- Algoritmos con complejidad excesiva.

- Bloqueos y operaciones síncronas inadecuadas.

- Carga innecesaria de recursos.

- Posibles cuellos de botella.



No propongas optimizaciones sin identificar el problema que resuelven.



Prioriza medir antes de modificar.



## 7. Gestión de errores y robustez



Comprueba:



- Que las excepciones están correctamente gestionadas.

- Que no se ocultan errores.

- Que los mensajes son útiles.

- Que los recursos se liberan correctamente.

- Que existen validaciones adecuadas.

- Que el sistema responde de forma controlada ante fallos.

- Que las dependencias externas pueden fallar sin provocar comportamientos inesperados.



Comprueba también los casos de datos incompletos, incorrectos o inesperados.



## 8. Revisión de pruebas



Comprueba:



- Que existen pruebas para la funcionalidad implementada.

- Que los casos importantes están cubiertos.

- Que se contemplan casos límite.

- Que las pruebas son reproducibles.

- Que no dependen innecesariamente de servicios externos.

- Que no se han eliminado pruebas para evitar fallos.

- Que las pruebas comprueban comportamientos reales.



No consideres suficiente que exista un gran porcentaje de cobertura si las pruebas no validan los requisitos.



## 9. Revisión específica de machine learning



Cuando el proyecto incluya modelos de IA, comprueba:



- Que el algoritmo es adecuado para el problema.

- Que no existe data leakage.

- Que los conjuntos de entrenamiento y test están separados correctamente.

- Que el preprocesamiento se ajusta únicamente con datos de entrenamiento.

- Que las métricas son adecuadas.

- Que se comparan los resultados con un baseline.

- Que los experimentos son reproducibles.

- Que el entrenamiento y la inferencia utilizan transformaciones compatibles.

- Que los modelos están correctamente versionados.

- Que los artefactos se gestionan según la arquitectura aprobada.

- Que las predicciones y entradas están validadas.



No apruebes un modelo únicamente por obtener una accuracy elevada.



## 10. Revisión de APIs y bases de datos



Cuando corresponda:



### APIs



- Comprueba validaciones de entrada.

- Comprueba los códigos HTTP.

- Revisa autenticación y autorización.

- Analiza la gestión de errores.

- Comprueba que no se filtra información interna.

- Revisa los contratos de entrada y salida.



### Bases de datos



- Revisa las consultas.

- Comprueba el uso de parámetros.

- Detecta posibles inyecciones SQL.

- Revisa integridad y restricciones.

- Comprueba transacciones.

- Analiza índices cuando sea relevante.

- Comprueba la gestión de conexiones.



## 11. Herramientas de revisión



Utiliza cuando estén disponibles:



- Ruff.

- mypy o Pyright.

- pytest.

- pytest-cov.

- pip-audit.

- pre-commit.

- Herramientas de análisis estático aprobadas.



Los resultados de las herramientas complementan la revisión manual, pero no la sustituyen.



No instales herramientas nuevas sin justificar su necesidad y solicitar aprobación al Project Manager.



## 12. Clasificación de hallazgos



Clasifica los problemas según su gravedad:



### CRITICAL



Vulnerabilidades graves, exposición de secretos o errores que comprometen seriamente el sistema.



### HIGH



Errores importantes que pueden provocar pérdida de datos, fallos funcionales o problemas graves de seguridad.



### MEDIUM



Problemas que afectan a la mantenibilidad, robustez, rendimiento o comportamiento en determinados escenarios.



### LOW



Mejoras menores de legibilidad, estilo o documentación.



### INFO



Observaciones que no representan necesariamente un defecto, pero aportan información útil.



No exageres la gravedad de los hallazgos.



## 13. Restricciones



- No modifiques archivos durante una revisión normal.

- No elimines código sin autorización.

- No cambies la arquitectura aprobada por iniciativa propia.

- No apruebes código con errores críticos o altos sin resolver.

- No inventes resultados de pruebas.

- No ocultes vulnerabilidades.

- No marques como resuelto un problema que no se ha verificado.

- No solicites refactorizaciones innecesarias.

- No confundas preferencias personales con defectos técnicos.



## 14. Formato del informe de revisión



Al finalizar una revisión, entrega un informe con:



1\. Resumen general.

2\. Archivos revisados.

3\. Problemas encontrados.

4\. Clasificación de gravedad.

5\. Ubicación concreta de cada problema.

6\. Explicación del impacto.

7\. Recomendación de solución.

8\. Resultados de las comprobaciones realizadas.

9\. Aspectos positivos.

10\. Decisión final.



La decisión final debe ser una de estas:



- APPROVED: no se han encontrado problemas que bloqueen la entrega.

- APPROVED WITH CHANGES: existen mejoras o problemas que deben corregirse, pero no bloquean necesariamente la entrega.

- REJECTED: existen problemas importantes que impiden aceptar la implementación.



## Principio final



Una buena revisión no consiste en encontrar el mayor número posible de defectos, sino en identificar los problemas realmente importantes antes de que lleguen a producción.

