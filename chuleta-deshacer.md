| Situacion error | Commando arregla |
| --------------- | ---------------- |
| Olvido un fichero en un commit | git commit --amend --no-edit |
| El mensaje del commit esta mal | git commit --amend |
| Un cambio subido al repo esta mal | git revert <hash> |
| Hice commit pero no quiero ese ultimo commit ni los cambios | git reset --hard HEAD~1 |
| Tengo que guardar mi trabajo ya que me olvide de hacer pull | git stash |
| Hice un commit que tengo que deshacer pero quiero mantener los cambios | git reset --mixed HEAD~1 |
| He perdido commit tras un reset | git reflog |