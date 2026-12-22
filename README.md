# Tableau de Bord — TP Administration Systeme Linux

**Date limite de rendu** : `dimanche 3 janvier 2027 a 23h59 (Europe/Paris)` (horodatage Git faisant foi).

## Equipe (1 a 3 membres maximum)

| NOM | Prenom | GitHub |
| :--- | :--- | :--- |
| EMRE | CENGIZ | `@emre6909` |
| ELBARI | Haitame | `@Haitame984` |
| PIOT | Nathan | `@raarspit` |

- **Identifiant deterministe (graine)** : `aabc42`
- **Port Web attribue (M05)** : `8608`

## Issue Tracker (`issues/`)

<!-- >>> issues-index >>> -->
| ID | Titre | Module | Type | Severite | Statut |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ISSUE-001 | [Liens symboliques et fichiers temporaires](issues/001-commandes-de-base-arborescence-liens-symboliques.md) | `M01-fs-links` | `incident` | `high` | `closed` |
| ISSUE-002 | [Classement des erreurs par hôte](issues/002-classement-des-erreurs-par-hôte.md) | `M02-pipes-vars` | `automation` | `medium` | `closed` |
| ISSUE-003 | [Isolation du processus runaway](issues/003-isolation-du-processus-runaway.md) | `M03-processes` | `performance` | `medium` | `closed` |
| ISSUE-004 | [Droits du groupe et authentification dédiée](issues/004-droits-du-groupe-et-authentification-dédiée.md) | `M04-users-pam` | `security-pam` | `medium` | `closed` |
| ISSUE-005 | [Serveur HTTP de l’équipe](issues/005-serveur-http-de-l-équipe.md) | `M05-web-nginx` | `build-deployment` | `medium` | `closed` |
| ISSUE-006 | [Croissance du journal applicatif](issues/006-croissance-du-journal-applicatif.md) | `M06-logs-rotate` | `incident` | `medium` | `closed` |
| ISSUE-007 | [Archivage planifié des données](issues/007-archivage-planifié-des-données.md) | `M07-bash-cron` | `automation` | `medium` | `closed` |
| ISSUE-008 | [Démarrage du worker système](issues/008-démarrage-du-worker-système.md) | `M08-systemd` | `incident` | `medium` | `closed` |
| ISSUE-009 | [Environnement graphique et pont audio](issues/009-environnement-graphique-et-pont-audio.md) | `M09-wayland-pipewire` | `incident` | `medium` | `closed` |
<!-- <<< issues-index <<< -->

## Bilan reflexif de l'equipe

<!-- >>> bilan-equipe >>> -->
### Ce qui a fonctionné

Les journaux conservés pour chaque module ont permis de retrouver les résultats exacts des essais. Pour M03, les deux processus affichaient le même taux de CPU. Le chemin de chaque script a permis de choisir le bon processus et de vérifier que le second fonctionnait encore après l’arrêt du premier.

### Les blocages rencontrés

Au départ, le terminal ne trouvait pas `./tp-cli` depuis le dossier personnel. Le passage dans le répertoire du dépôt a suffi pour lancer la commande. Le blocage le plus important est arrivé au premier contrôle, avec sept modules validés sur neuf. La sauvegarde M07 existait et le service M08 était actif, mais les tests avec `sudo` avaient masqué une différence de droits. Le compte `nathan` ne pouvait pas lire le script de sauvegarde, son journal ni le fichier de statut du service. Après l’ajout de droits ciblés par ACL [@local_setfacl], les neuf modules ont passé le contrôle.

### Ce que montre le diagnostic

Pour une prochaine intervention, il serait utile de vérifier chaque résultat avec le compte qui doit l’exploiter et de modifier un seul droit à la fois. Ici, les trois droits ont changé ensemble. Le dernier contrôle confirme le résultat global sans établir lequel de ces changements était indispensable. Il reste aussi à distinguer le succès d’une exécution manuelle de celui d’une tâche planifiée.

### Répartition et recours à l’IA

Nous avons effectué les déploiements, exécuté les scripts et suivi les résultats sur notre machine virtuelle. Nous avons utilisé Codex (GPT-6) pour le diagnostic, la génération des scripts et la rédaction des tickets. Codex a rédigé cette synthèse à partir des traces de la VM. Cette utilisation dépasse le tutorat prévu par le sujet.

Le champ `assignee` désigne la personne chargée de relire chaque fiche. Le retour personnel des trois membres reste à recueillir.
<!-- <<< bilan-equipe <<< -->
