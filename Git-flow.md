# Git flow (Branches et versions)

## Exemple de base

Considérez le diagramme de flux suivant :

![Diagramme sans nom drawio (2)](https://github.com/krndeyedev/laravelSN-theCommunity/assets/14933061/6b57bcdd-f81e-4b20-92ea-d36fb886a71b)


Le diagramme représente une version simplifiée du flux git depuis la fonctionnalité et le correctif jusqu'à la version. Le référentiel contient 4 branches protégées : `main`, `beta`, `develop` et `hotfix`. Ce sont des branches dans lesquelles aucun développeur ne s'engagera et ne poussera directement, elles sont utilisées pour gérer les versions par les responsables du projet.

## Branches

### Main

`main` est la branche qui suit le plus étroitement l'environnement de production. Les validations sont poussées vers cette branche via des demandes de fusion de « bêta » et « hotfix ». Ces demandes de fusion sont traitées uniquement par les responsables du projet. Une fois les modifications fusionnées dans cette branche, une version est créée (ex : `v1.0.1` ou `v1.1.0` sur le schéma ci-dessus) et la base de code est déployée dans l'environnement de production.

### bêta

Le flux git suit une version préliminaire avant le flux de version. La branche `beta` suit de près l'environnement PreProd. Lorsqu'il sera temps de lancer une nouvelle version préliminaire, un responsable du projet créera une demande de fusion de « develop » vers « bêta ». Lorsque la demande de fusion est acceptée, une nouvelle version préliminaire (ex : `v1.1.0-beta.1` sur le diagramme ci-dessus) est créée et la base de code est déployée dans l'environnement PreProd auquel les UAT(User Acceptance Test) peuvent démarrer. S'il y a un problème pendant les UAT, une demande de fusion est créée avec le correctif depuis une branche de correctif directement vers « bêta ».

### develop

`develop` est la branche qui contient tous les commits à déployer dans la prochaine version. Les validations sont poussées vers cette branche via des demandes de fusion provenant des branches de sous-projet et des branches de `fix/feature`.

### correctif

Les correctifs de bugs urgents et critiques passent par cette branche afin de contourner les versions. Seuls les problèmes de la plus haute priorité passent par cette branche et nécessitent l'approbation d'un responsable du projet qui gérera le déploiement du correctif. Lorsqu'un correctif est prêt à être déployé, un responsable du projet créera une demande de fusion du `hotfix` vers `main`.

### branches de sous-projet

Les branches de sous-projet (`blog` par exemple) sont des branches sur lesquelles les équipes de sous-projet peuvent travailler. Ils fonctionnent comme des branches `fix/feature`. Lorsque l'équipe du sous-projet est prête pour une version, elle crée une demande de fusion de la « branche du sous-projet » vers « developp ». Un responsable du projet examinera ensuite la demande de fusion et une fois prête, elle sera fusionnée dans « develop ».

### branches de correctifs/fonctionnalités

Les fonctionnalités simples et les correctifs non urgents qui ne sont pas liés à un sous-projet spécifique passent par les « branches de correctifs/fonctionnalités ». Comme pour les branches de sous-projet, lorsque le développeur est prêt pour une version, il crée une demande de fusion de la branche `sous-projet` vers `develop`. Un responsable du projet examinera ensuite la demande de fusion et une fois prête, elle sera fusionnée dans `develop`.

## Versions

### Gestion des versions

Les versions génèrent une balise de version (`vx.x.x` pour les versions et `vx.x.x-beta.x` pour les versions préliminaires). Cette balise est créée avant un déploiement en PreProd ou Production et se base sur les commits depuis la dernière version. Il détermine comment incrémenter la balise de version en examinant les messages de validation, c'est pourquoi des validations conventionnelles sont nécessaires. 

## Convention de commit


Les messages de validation des commits dans ce référentiel doivent respecter les [conventional commit specification](https://www.conventionalcommits.org/fr/v1.0.0/).

### Un résumé rapide

Les messages de commit doivent respecter la spécification suivante:

```plaintext
<type>(<optional scope>): <description>
```

### Type

| Type | Description |
|------|-------------|
| docs | Spécifie les modifications uniquement dans la documentation du projet. |
| feat | Spécifie une nouvelle fonctionnalité qui sera visible par l'utilisateur final. |
| fix | Spécifie un bug fix. |
| perf | Spécifie les modifications qui améliorent les performances. |
| refactor | Spécifie un changement de code qui ne corrige pas de bug ni n'ajoute de fonctionnalité. |
| revert | Utilisé uniquement par les responsables du projet. Annule un commit passé en cas de problèmes critiques avant le déploiement. |
| test | Spécifie les modifications de code concernant uniquement les classes de test. |
| admin | Spécifie les modifications de code concernant uniquement la partie administration. |

### Scope

Les scopes facultatives spécifient une partie du projet affectée par la validation. Par exemple, le sous-projet (ex : Blog) peut être un scope.

### Exemple

```plaintext
feat(BLOG): Add time ago to single post page
```