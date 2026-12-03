# Bitácora del laboratorio de rescate

## 1. Ver el historial

- `git log` mostró el identificador completo del commit, el autor, la fecha y el mensaje.
- `git log --oneline` resumió cada commit en una línea con su identificador abreviado y su mensaje. El commit de preparación apareció como `971002d feat: agrega notas y bitácora`.
- `git log --oneline --graph --all` añadió un gráfico en texto y mostró los commits alcanzables desde todas las referencias. En ese momento el historial era lineal.

El código inicial es el **hash** del commit. Identifica ese commit y permite referirse a él en otros comandos.

## 2. Revisar un cambio antes del commit

Ejecuté `git diff`, `git add notas.txt`, `git diff` y `git diff --staged`. El primer `git diff` mostró el cambio en la línea 2. Después de `git add`, el segundo quedó vacío porque el archivo de trabajo y el área de preparación ya coincidían. `git diff --staged` comparó el área de preparación con el último commit y mostró lo que iba a guardar. Luego hice el commit del cambio.

## 3. Recuperar un archivo borrado

Borré `notas.txt` y confirmé el borrado con `git status`. Ejecuté `git restore notas.txt` y verifiqué que volvieron las tres líneas, incluida la que modifiqué en el reto anterior. Este comando copia al archivo de trabajo la versión del área de preparación. Si el archivo siempre hubiera estado sin seguimiento y nunca lo hubiera agregado ni guardado, Git carecería de una copia que restaurar. Si ya lo hubiera agregado al área de preparación, podría recuperarlo desde allí incluso antes del primer commit.

## 4. Sacar un archivo del área de preparación

Agregué `secreto.env` con `git add .` y lo retiré con `git restore --staged secreto.env`. Pasó de estar preparado a quedar sin seguimiento y conservé el archivo en la carpeta de trabajo. `git restore archivo` modifica la copia de trabajo. `git restore --staged archivo` modifica el área de preparación. Añadí `*.env` a `.gitignore` y comprobé con `git check-ignore secreto.env` que la regla se aplicaba.

## 5. Corregir el mensaje del último commit

`git commit --amend -m "docs: agrega línea 4 a notas"` reemplazó el commit local `567933f`, que tenía el mensaje «cambios», por `eb8e8b5`, que tiene el mensaje corregido. Los cambios de la línea 4 quedaron guardados. Verifiqué el mensaje con `git log --oneline` y envié solo el commit corregido a GitHub.

## 6. Deshacer un commit ya enviado

Vacié `notas.txt`, hice el commit `2e43c2d` y comprobé que el archivo estaba vacío en GitHub. `git revert --no-edit HEAD` creó el commit `0d840e9` con los cambios inversos y recuperó las cuatro líneas. El commit que vació el archivo sigue en el historial. Pude enviar la corrección con un `git push` normal porque se añadió un commit al historial compartido.

## 7. Deshacer un commit local y conservar el trabajo

Creé el commit provisional `570410a` y ejecuté `git reset --soft HEAD~1` antes de hacer `push`. La rama volvió al commit anterior y `borrador.txt` quedó preparado, como confirmó `git status`. Completé el archivo y guardé un nuevo commit. Usaría `reset --soft` para rehacer un commit local conservando los cambios preparados. Usaría `revert` para corregir un commit que ya se compartió.

## 8. Guardar trabajo a medias y cambiar de rama

Agregué la línea 5 de `notas.txt` y ejecuté `git stash` para guardar el cambio temporalmente sin hacer commit. Confirmé que la carpeta de trabajo quedó limpia y que `git stash list` mostraba una entrada. Cambié a `fix/urgente` con `git switch -c fix/urgente`, regresé con `git switch main` y ejecuté `git stash pop`. El cambio reapareció en `notas.txt` y la entrada salió de la lista. Guardé la línea recuperada en un commit.

## Historial al terminar los retos

Resultado de `git log --oneline --graph` justo antes de guardar esta bitácora.

```text
* 0e91ac9 docs: agrega línea 5 a notas
* ecca8e9 feat: agrega borrador completo
* 0d840e9 Revert "fix: limpia notas"
* 2e43c2d fix: limpia notas
* eb8e8b5 docs: agrega línea 4 a notas
* eaed983 chore: agrega .gitignore para archivos .env
* 57b71c7 docs: modifica línea 2 de notas
* 971002d feat: agrega notas y bitácora
* 85dd678 docs: inicializa el repositorio
```
