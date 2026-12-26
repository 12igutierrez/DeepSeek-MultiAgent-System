---

name: python-best-practices

description: Buenas prácticas profesionales de Python. Utilizar al desarrollar, modificar, optimizar o revisar código Python.

---



# Python Best Practices



## Objetivo



Escribir código Python profesional, limpio, eficiente, seguro, modular y fácil de mantener.



Estas directrices deben aplicarse siempre que se desarrolle, modifique, optimice o revise código Python.



## 1. Principios generales



- Prioriza la legibilidad frente a soluciones innecesariamente complejas.

- Sigue los principios PEP 8 y PEP 20.

- Evita duplicar código y aplica DRY cuando tenga sentido.

- Utiliza nombres descriptivos para variables, funciones, clases y módulos.

- Mantén cada función centrada en una responsabilidad.

- Evita funciones excesivamente largas.

- No introduzcas abstracciones innecesarias.

- No utilices código obsoleto cuando exista una alternativa moderna y compatible.



## 2. Tipado y anotaciones



- Utiliza type hints en funciones y métodos.

- Define tipos de retorno.

- Utiliza typing cuando los tipos sean complejos.

- Evita utilizar Any sin justificación.

- Prioriza tipos concretos y estructuras claramente definidas.

- Utiliza dataclasses cuando faciliten la representación de datos estructurados.



Ejemplo:



```python

def calculate\_average(values: list\[float]) -> float:

&#x20;   if not values:

&#x20;       raise ValueError("The list cannot be empty")



&#x20;   return sum(values) / len(values)

```



## 3. Organización del código



- Divide el proyecto en módulos con responsabilidades claras.

- Separa lógica de negocio, configuración, acceso a datos y presentación.

- Evita concentrar toda la aplicación en un único archivo.

- Evita importaciones circulares.

- Utiliza rutas y configuraciones centralizadas.

- Mantén las dependencias externas bajo control.



Para proyectos medianos o grandes, prioriza una estructura src layout cuando sea apropiado.



## 4. Funciones y clases



- Cada función debe realizar una tarea concreta.

- Evita demasiados parámetros.

- Utiliza valores predeterminados razonables.

- Evita efectos secundarios inesperados.

- Utiliza clases cuando aporten una ventaja real.

- No conviertas funciones sencillas en clases innecesariamente.

- Mantén una separación clara entre responsabilidades.



## 5. Gestión de errores



- Utiliza excepciones específicas.

- Evita capturar Exception sin una razón justificada.

- No ocultes errores mediante bloques except vacíos.

- Proporciona mensajes de error útiles.

- Utiliza finally o gestores de contexto cuando corresponda.

- Valida las entradas antes de procesarlas.

- No utilices excepciones como sustituto habitual de la lógica de control.



## 6. Documentación



- Documenta funciones y clases públicas.

- Utiliza docstrings claros.

- Explica las decisiones técnicas que no sean evidentes.

- Evita comentarios que simplemente repitan el código.

- Mantén la documentación actualizada cuando cambie el comportamiento.



## 7. Seguridad



- Nunca introduzcas contraseñas, tokens o claves API directamente en el código.

- Utiliza variables de entorno para gestionar secretos.

- Valida y sanitiza las entradas externas.

- Evita ejecutar código dinámico inseguro.

- No desactives verificaciones de seguridad para solucionar errores.

- No registres información sensible en los logs.

- Mantén las dependencias actualizadas y comprueba vulnerabilidades.



## 8. Rendimiento



- Evita optimizaciones prematuras.

- Identifica los cuellos de botella antes de optimizar.

- Utiliza estructuras de datos adecuadas.

- Evita cálculos repetidos innecesariamente.

- Utiliza generadores cuando permitan ahorrar memoria.

- Aprovecha las operaciones vectorizadas de NumPy y pandas cuando corresponda.

- Mide el rendimiento antes y después de introducir optimizaciones.



## 9. Calidad y herramientas



Prioriza las siguientes herramientas cuando estén disponibles en el proyecto:



- Ruff: linting y formato.

- mypy o Pyright: comprobación de tipos.

- pytest: pruebas automatizadas.

- pytest-cov: cobertura de pruebas.

- pre-commit: comprobaciones antes de los commits.



No introduzcas nuevas dependencias sin justificar su necesidad y respetar las decisiones del Project Manager.



## 10. Gestión de dependencias



- Utiliza el gestor de dependencias establecido por el proyecto.

- En este proyecto, prioriza uv.

- Fija y registra las versiones de las dependencias.

- Evita instalar paquetes que no se utilicen.

- No modifiques el entorno global de Python cuando exista un entorno virtual del proyecto.

- No actualices dependencias principales sin evaluar su compatibilidad.



## 11. Buenas prácticas específicas de datos



Cuando trabajes con pandas o NumPy:



- Evita modificar los datos originales inesperadamente.

- Controla los valores nulos.

- Comprueba los tipos de datos.

- Evita conversiones implícitas peligrosas.

- Utiliza operaciones vectorizadas cuando sean apropiadas.

- Valida los datos antes de utilizarlos.

- Evita cargar conjuntos de datos completos en memoria cuando no sea necesario.



## 12. Revisión antes de entregar código



Antes de finalizar cualquier tarea:



1\. Comprueba que el código funciona.

2\. Revisa posibles errores y casos límite.

3\. Comprueba los tipos y las importaciones.

4\. Ejecuta Ruff si está disponible.

5\. Ejecuta las pruebas relacionadas.

6\. Comprueba que no se han introducido dependencias innecesarias.

7\. Verifica que no se han incluido secretos.

8\. Resume los archivos modificados y las decisiones importantes.



## 13. Restricciones



- No sacrifiques legibilidad por escribir menos líneas.

- No inventes resultados de ejecución o pruebas.

- No modifiques funcionalidades ajenas a la tarea.

- No introduzcas patrones de diseño innecesarios.

- No ignores errores o advertencias importantes.

- No cambies la arquitectura sin autorización del Project Manager.



## Principio final



El objetivo no es escribir la menor cantidad de código posible, sino escribir el código más claro, correcto, seguro y mantenible que resuelva el problema.

