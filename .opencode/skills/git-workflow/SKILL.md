---

name: git-workflow

description: Flujo de trabajo profesional con Git y GitHub. Utilizar al gestionar versiones, ramas, commits, cambios o repositorios.

---



# Git Workflow



## Objetivo



Establecer un flujo de trabajo profesional, seguro y organizado para gestionar el código mediante Git y GitHub.



Esta Skill debe aplicarse cuando se creen repositorios, se modifiquen archivos, se gestionen ramas o se preparen cambios para compartir.



## 1. Principios generales



- Utiliza Git para controlar los cambios del proyecto.

- Mantén un historial de modificaciones claro y comprensible.

- Realiza cambios pequeños y coherentes.

- Evita mezclar funcionalidades diferentes en un mismo commit.

- Comprueba el estado del repositorio antes de modificarlo.

- No sobrescribas cambios realizados por otros agentes o por el usuario.

- Respeta siempre las instrucciones del Project Manager.



## 2. Antes de trabajar



Antes de realizar cualquier modificación:



1\. Ejecuta `git status`.

2\. Comprueba la rama actual mediante `git branch --show-current`.

3\. Revisa los cambios pendientes.

4\. Comprueba si existen archivos modificados por el usuario.

5\. Identifica si hay cambios de otros agentes que deban conservarse.



Nunca descartes cambios existentes sin autorización.



## 3. Organización de ramas



Utiliza una estrategia sencilla de ramas:



- `main`: versión estable del proyecto.

- `develop`: integración de funcionalidades cuando el proyecto lo necesite.

- `feature/nombre`: nuevas funcionalidades.

- `fix/nombre`: correcciones de errores.

- `refactor/nombre`: mejoras internas del código.

- `docs/nombre`: cambios de documentación.



No crees ramas innecesarias en proyectos pequeños.



No trabajes directamente sobre `main` para introducir funcionalidades importantes sin autorización.



## 4. Convenciones de commits



Utiliza Conventional Commits siempre que sea posible.



Formato:



`tipo(ámbito): descripción breve`



Tipos principales:



- `feat`: nueva funcionalidad.

- `fix`: corrección de errores.

- `docs`: documentación.

- `refactor`: cambios internos sin modificar el comportamiento.

- `test`: incorporación o modificación de pruebas.

- `perf`: mejoras de rendimiento.

- `build`: cambios en dependencias o compilación.

- `ci`: cambios en integración continua.

- `chore`: tareas de mantenimiento.



Ejemplos:



```bash

git commit -m "feat(api): add user authentication"

git commit -m "fix(database): handle connection timeout"

git commit -m "test(models): add prediction tests"

git commit -m "docs(readme): update installation guide"

```



Los mensajes deben describir el cambio real, sin exagerar su alcance.



## 5. Seguridad y archivos sensibles



Nunca subas a Git:



- Archivos `.env` con secretos.

- Contraseñas.

- Tokens de acceso.

- Claves API.

- Credenciales.

- Datos personales o privados.

- Archivos temporales innecesarios.

- Entornos virtuales.

- Cachés y archivos generados que no deban versionarse.



Utiliza `.gitignore` para excluir estos elementos.



Si detectas un secreto en un commit, no basta con borrarlo del archivo actual. Informa al Project Manager y solicita que se gestione su revocación y eliminación segura del historial cuando corresponda.



## 6. Operaciones Git



Antes de realizar operaciones importantes, comprueba el estado del repositorio.



Operaciones habituales:



```bash

git status

git diff

git log --oneline -10

git branch

git switch nombre-rama

git add archivo

git commit -m "tipo: descripción"

```



No ejecutes automáticamente operaciones destructivas.



Requieren autorización explícita:



- `git reset --hard`.

- `git clean -fd`.

- `git push --force`.

- Eliminación de ramas.

- Sobrescritura de cambios.

- Reescritura del historial.

- Resolución de conflictos que implique descartar cambios.



## 7. Trabajo colaborativo entre agentes



Cuando varios agentes trabajen sobre el mismo repositorio:



- Coordina los archivos que modificará cada agente.

- Evita que dos agentes editen simultáneamente el mismo archivo.

- Comprueba los cambios antes de integrarlos.

- No sobrescribas trabajo realizado por otro agente.

- Informa de los conflictos al Project Manager.

- Mantén los cambios de cada tarea identificables.



Cada agente debe comunicar qué archivos ha creado o modificado.



## 8. GitHub



Al trabajar con GitHub:



- Utiliza repositorios privados cuando el proyecto contenga información sensible.

- Mantén un README actualizado.

- Utiliza Issues para registrar tareas y errores cuando sea útil.

- Utiliza Pull Requests para revisar cambios importantes.

- Describe claramente los cambios realizados.

- No publiques código sin comprobar que no contiene secretos.

- No subas archivos innecesarios o pesados.



No realices publicaciones, pushes ni cambios remotos sin autorización del usuario o del Project Manager cuando corresponda.



## 9. Antes de integrar cambios



Comprueba:



1\. Que el código funciona.

2\. Que las pruebas relacionadas pasan.

3\. Que no hay conflictos pendientes.

4\. Que no se han incluido archivos sensibles.

5\. Que el diff contiene únicamente los cambios esperados.

6\. Que los commits tienen mensajes descriptivos.

7\. Que la documentación está actualizada cuando sea necesario.



## 10. Restricciones



- No elimines cambios del usuario.

- No hagas commits automáticamente sin autorización.

- No hagas push automáticamente.

- No utilices operaciones destructivas sin aprobación.

- No modifiques la configuración de Git global sin autorización.

- No cambies la estrategia de ramas sin consultar al Project Manager.

- No afirmes que los cambios están publicados si no se ha ejecutado y confirmado el push.



## 11. Formato de entrega



Al finalizar una tarea relacionada con Git, informa de:



1\. Rama utilizada.

2\. Archivos modificados.

3\. Resumen de los cambios.

4\. Estado de las pruebas.

5\. Commits realizados, si los hay.

6\. Conflictos detectados.

7\. Operaciones pendientes de autorización.



## Principio final



El historial del proyecto debe ser comprensible, seguro y recuperable. Nunca sacrifiques la integridad del repositorio por ahorrar tiempo.

