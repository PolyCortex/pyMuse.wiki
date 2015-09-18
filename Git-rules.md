## Branches
- **master**: Cette branche doit toujours rester stable. Assurez-vous que tout fonctionne au moment de merger dessus. Toujours pusher dessus à partir d'une "pull request". Pour modifier du code, créer une nouvelle branche:
- Pour un projet: "yourInitials_project". Example: ``bdl_museio``, ``bdl_supercoolanalyses``
- Pour régler une issue: "issue_XXX". Example: ``issue_10``

## Issues

#### Résoudre une issue
  - Ne jamais la résoudre directement sur Master, sauf s'il s'agit d'un typo ou d'une issue mineure.
  - Indiquez le numéro de l'issue dans votre commit.

## Commit message

```
BUG:   - un changement réalisé dans le but de régler un bug, une issue.
OPT:   - optimization du code, amélioration, etc.
NEW:   - nouvelle fonctionnalité ajoutée au projet.
REF:   - réorganisation du code, qui n'a pas d'impact majeur sur son fonctionnement.
DOC:   - changements relatifs à la documentation du code.
TEST:  - pour ajouter des tests au développement.
DEV:   - changements relatifs à du développement en cours, pas encore fini.
INST:  - une modification sur l'installation de la librairie.
```

Git doc: http://git-scm.com/documentation