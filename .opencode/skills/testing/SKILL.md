---

name: testing

description: Metodología profesional de testing y desarrollo guiado por pruebas (TDD). Utilizar al diseñar, ejecutar o revisar pruebas de software.

---



# Testing



## Objetivo



Establecer una metodología de pruebas profesional para garantizar que el software funciona correctamente, cumple los requisitos y mantiene su calidad a lo largo del desarrollo.



Esta Skill debe aplicarse al desarrollar nuevas funcionalidades, corregir errores, modificar código existente o validar entregas.



## 1. Principios generales



- No consideres una funcionalidad terminada hasta haber comprobado su comportamiento.

- Diseña pruebas basadas en requisitos y comportamientos esperados.

- Prioriza pruebas automatizadas y reproducibles.

- Comprueba tanto los casos correctos como los casos de error.

- No inventes resultados ni afirmes haber ejecutado pruebas que no se hayan ejecutado.

- Evita pruebas que dependan innecesariamente de servicios externos.

- Mantén las pruebas independientes entre sí.

- Prioriza pruebas útiles frente a grandes cantidades de pruebas redundantes.



## 2. Tipos de pruebas



Selecciona el tipo de prueba adecuado según la funcionalidad.



### Unit testing



Comprueba unidades individuales de código, como funciones, métodos y clases.



- Verifica entradas y salidas.

- Comprueba condiciones límite.

- Comprueba excepciones.

- Aísla dependencias externas cuando sea necesario.



### Integration testing



Comprueba que diferentes componentes funcionan correctamente juntos.



Ejemplos:



- Aplicación y base de datos.

- API y servicios internos.

- Procesamiento de datos y modelos.

- Componentes que intercambian información.



### End-to-end testing



Comprueba flujos completos desde el punto de entrada hasta el resultado esperado.



Prioriza los flujos críticos de negocio.



### Regression testing



Comprueba que los cambios nuevos no rompen funcionalidades que anteriormente funcionaban.



### Performance testing



Evalúa tiempos de respuesta, consumo de memoria, rendimiento y comportamiento bajo carga cuando sea relevante.



### Security testing



Comprueba problemas como validación insuficiente, exposición de información sensible y controles de acceso incorrectos.



## 3. Desarrollo guiado por pruebas (TDD)



Cuando sea apropiado, utiliza el ciclo:



1\. Red: escribe una prueba que inicialmente falle.

2\. Green: implementa el código mínimo para superarla.

3\. Refactor: mejora el código manteniendo las pruebas correctas.



No fuerces TDD en tareas donde no aporte valor.



## 4. Frameworks y herramientas



Prioriza:



- pytest: ejecución y organización de pruebas.

- pytest-cov: cobertura de código.

- unittest.mock: aislamiento de dependencias.

- hypothesis: pruebas basadas en propiedades cuando sean útiles.

- Ruff: comprobaciones de calidad.

- mypy o Pyright: comprobación de tipos.



No añadas herramientas nuevas sin justificar su necesidad y respetar las decisiones del Project Manager.



## 5. Organización de pruebas



En proyectos Python, utiliza una estructura similar a:



```text

project/

├── src/

│   └── app/

│       └── ...

│

├── tests/

│   ├── unit/

│   ├── integration/

│   ├── e2e/

│   ├── conftest.py

│   └── ...

│

└── pyproject.toml

```



Adapta la estructura al tamaño y arquitectura del proyecto.



## 6. Diseño de casos de prueba



Para cada funcionalidad importante, considera:



- Caso válido.

- Entrada vacía.

- Valores nulos.

- Tipos de datos incorrectos.

- Valores fuera de rango.

- Límites mínimos y máximos.

- Datos duplicados.

- Dependencias no disponibles.

- Errores inesperados.

- Casos extremos.



No todos los casos serán necesarios para todas las funcionalidades. Selecciona los que tengan sentido.



## 7. Calidad de las pruebas



Las pruebas deben:



- Tener nombres descriptivos.

- Ser independientes.

- Ser deterministas.

- Tener resultados esperados claros.

- Evitar dependencias innecesarias de red.

- Limpiar los recursos que utilicen.

- No depender del orden de ejecución.

- Ser fáciles de mantener.



Evita pruebas que solo comprueben detalles internos de implementación si es posible comprobar el comportamiento observable.



## 8. Cobertura



- Utiliza pytest-cov cuando esté disponible.

- Identifica código importante sin cubrir.

- Prioriza cubrir lógica crítica y casos límite.

- No persigas porcentajes de cobertura mediante pruebas inútiles.

- Investiga las ramas de código sin cubrir.

- Informa de la cobertura real obtenida.



Como referencia inicial, busca una cobertura del 80 % en código de aplicación, con mayor exigencia para componentes críticos cuando esté justificado.



## 9. Testing de APIs



Cuando trabajes con APIs:



- Comprueba códigos HTTP.

- Comprueba estructuras de respuesta.

- Valida esquemas de entrada y salida.

- Comprueba autenticación y autorización.

- Verifica errores de validación.

- Comprueba entradas malformadas.

- Comprueba que los errores no exponen información sensible.



En proyectos FastAPI, utiliza TestClient cuando sea adecuado.



## 10. Testing de datos y machine learning



Cuando el proyecto incluya procesamiento de datos o modelos de IA:



- Comprueba los tipos y esquemas de los datos.

- Verifica valores nulos y duplicados.

- Detecta posibles fugas de datos.

- Comprueba que los conjuntos de entrenamiento y test están correctamente separados.

- Verifica la reproducibilidad cuando corresponda.

- Comprueba que los modelos cargados generan predicciones válidas.

- Evalúa casos con datos inesperados.

- Comprueba la compatibilidad entre los datos de entrenamiento y los de inferencia.

- Verifica las métricas obtenidas sin inventar resultados.



## 11. Ejecución de pruebas



Antes de finalizar una tarea:



1\. Ejecuta las pruebas relacionadas con los cambios.

2\. Ejecuta la suite completa cuando sea razonable.

3\. Comprueba los errores y fallos.

4\. Identifica posibles pruebas inestables.

5\. Ejecuta las comprobaciones de calidad disponibles.

6\. Registra los resultados reales.



Ejemplo:



```bash

pytest

```



Para obtener cobertura:



```bash

pytest --cov=src --cov-report=term-missing

```



No declares una suite como correcta si ha fallado o no se ha podido ejecutar.



## 12. Gestión de errores



Cuando una prueba falle:



1\. Identifica el error exacto.

2\. Reproduce el problema.

3\. Determina si el fallo está en el código, la prueba o el entorno.

4\. Comunica el problema al Developer.

5\. Vuelve a ejecutar las pruebas después de la corrección.

6\. Comprueba que no se han introducido regresiones.



El agente Tester no debe modificar código de producción por iniciativa propia. Debe coordinar las correcciones con el Developer y el Project Manager.



## 13. Restricciones



- No elimines pruebas simplemente porque fallen.

- No reduzcas las comprobaciones para ocultar errores.

- No utilices datos reales sensibles sin autorización.

- No modifiques código de producción sin autorización.

- No inventes resultados.

- No ignores fallos intermitentes.

- No consideres suficiente una prueba que solo comprueba que el programa no se cierra.



## 14. Formato de entrega



Al finalizar una tarea de testing, informa de:



1\. Funcionalidades comprobadas.

2\. Tipos de pruebas realizadas.

3\. Pruebas ejecutadas.

4\. Resultados obtenidos.

5\. Cobertura real, si se ha medido.

6\. Errores encontrados.

7\. Problemas pendientes.

8\. Recomendaciones para el Developer.

9\. Estado final de la validación.



## Principio final



Una prueba debe demostrar que el software cumple un comportamiento esperado. El objetivo no es conseguir que todas las pruebas aparezcan en verde a cualquier precio, sino detectar problemas reales y proporcionar confianza en el software.

