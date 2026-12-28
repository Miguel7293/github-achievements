# Deshacer cambios en Git

| Situación | Comando |
|---|---|
| Quitar un archivo del área de preparación | `git restore --staged archivo` |
| Descartar cambios locales de un archivo | `git restore archivo` |
| Corregir el mensaje del último commit | `git commit --amend` |
| Deshacer el último commit y conservar los cambios | `git reset --soft HEAD~1` |
| Revertir un commit que ya se subió | `git revert <commit>` |

**Cuidado:** `git restore archivo` borra los cambios sin guardar y no se pueden
recuperar con Git. Evita `--amend` y `reset` en commits que ya compartiste;
en ese caso usa `git revert`.
