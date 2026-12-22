---
id: "ISSUE-002"
title: "Classement des erreurs par hôte"
module: "M02-pipes-vars"
type: "automation"
severity: "medium"
status: "closed"
assignee: "Haitame ELBARI (@Haitame984)"
---

# ISSUE-002 — Classement des erreurs par hôte

## 1. Observations
Début du journal du script de résolution sur la VM.
```text
+ cd /opt/tp-linux/aabc42/m02
+ head raw_events.log
2026-12-10T10:01:00Z LEVEL=ERROR HOST=srv-alpha-aa CODE=E503 TAG=aabc42 msg="timeout"
2026-12-10T10:02:00Z LEVEL=ERROR HOST=srv-alpha-aa CODE=E503 TAG=aabc42 msg="timeout"
2026-12-10T10:03:00Z LEVEL=ERROR HOST=srv-alpha-aa CODE=E503 TAG=aabc42 msg="timeout"
2026-12-10T10:04:00Z LEVEL=ERROR HOST=srv-alpha-aa CODE=E503 TAG=aabc42 msg="timeout"
2026-12-10T10:05:00Z LEVEL=ERROR HOST=srv-alpha-aa CODE=E503 TAG=aabc42 msg="timeout"
2026-12-10T10:06:00Z LEVEL=ERROR HOST=srv-alpha-aa CODE=E503 TAG=aabc42 msg="timeout"
2026-12-10T10:07:00Z LEVEL=ERROR HOST=srv-alpha-aa CODE=E503 TAG=aabc42 msg="timeout"
2026-12-10T11:01:00Z LEVEL=ERROR HOST=srv-beta-bc CODE=E500 TAG=aabc42 msg="crash"
2026-12-10T11:02:00Z LEVEL=ERROR HOST=srv-beta-bc CODE=E500 TAG=aabc42 msg="crash"
2026-12-10T11:03:00Z LEVEL=ERROR HOST=srv-beta-bc CODE=E500 TAG=aabc42 msg="crash"
```
## 2. Investigation automatisée

Les événements INFO ou WARN faussent-ils le classement ?

Journal chronologique des commandes et sorties, tentatives interrompues comprises.
```text
+ cd /opt/tp-linux/aabc42/m02
+ head raw_events.log
2026-12-10T10:01:00Z LEVEL=ERROR HOST=srv-alpha-aa CODE=E503 TAG=aabc42 msg="timeout"
2026-12-10T10:02:00Z LEVEL=ERROR HOST=srv-alpha-aa CODE=E503 TAG=aabc42 msg="timeout"
2026-12-10T10:03:00Z LEVEL=ERROR HOST=srv-alpha-aa CODE=E503 TAG=aabc42 msg="timeout"
2026-12-10T10:04:00Z LEVEL=ERROR HOST=srv-alpha-aa CODE=E503 TAG=aabc42 msg="timeout"
2026-12-10T10:05:00Z LEVEL=ERROR HOST=srv-alpha-aa CODE=E503 TAG=aabc42 msg="timeout"
2026-12-10T10:06:00Z LEVEL=ERROR HOST=srv-alpha-aa CODE=E503 TAG=aabc42 msg="timeout"
2026-12-10T10:07:00Z LEVEL=ERROR HOST=srv-alpha-aa CODE=E503 TAG=aabc42 msg="timeout"
2026-12-10T11:01:00Z LEVEL=ERROR HOST=srv-beta-bc CODE=E500 TAG=aabc42 msg="crash"
2026-12-10T11:02:00Z LEVEL=ERROR HOST=srv-beta-bc CODE=E500 TAG=aabc42 msg="crash"
2026-12-10T11:03:00Z LEVEL=ERROR HOST=srv-beta-bc CODE=E500 TAG=aabc42 msg="crash"
+++ dirname /opt/tp-linux/aabc42/m02
++ basename /opt/tp-linux/aabc42
+ tag=aabc42
+ grep ' LEVEL=ERROR ' raw_events.log
+ awk '{sub(/^HOST=/,"",$3);print $3}'
+ sort
+ uniq -c
+ sort -k1,1nr -k2,2
+ awk '{print $1,$2}'
+ sudo tee top_errors.txt
7 srv-alpha-aa
4 srv-beta-bc
3 srv-gamma-42
++ awk '{n+=$1} END{print n}' top_errors.txt
+ total=14
++ awk 'NR==1{print $2}' top_errors.txt
+ host=srv-alpha-aa
+ printf 'TOTAL_ERRORS=%s\nTOP_HOST=%s\nTEAM_TAG=%s\n' 14 srv-alpha-aa aabc42
+ sudo tee summary.env
TOTAL_ERRORS=14
TOP_HOST=srv-alpha-aa
TEAM_TAG=aabc42
++ grep -c ' LEVEL=ERROR ' raw_events.log
+ [[ 14 == \1\4 ]]
+ [[ -n srv-alpha-aa ]]

```
## 3. Analyse technique

Le tri rapproche les noms identiques pour que `uniq -c` puisse les compter. Le classement donne 7 erreurs pour `srv-alpha-aa`, 4 pour `srv-beta-bc` et 3 pour `srv-gamma-42`. La somme de 14 concorde avec le comptage direct des lignes ERROR.

## 4. Procédure automatisée
```bash
cd /opt/tp-linux/aabc42/m02
head raw_events.log
tag=$(basename "$(dirname "$PWD")")
grep ' LEVEL=ERROR ' raw_events.log | awk '{sub(/^HOST=/,"",$3);print $3}' | sort | uniq -c | sort -k1,1nr -k2,2 | awk '{print $1,$2}' | sudo tee top_errors.txt
total=$(awk '{n+=$1} END{print n}' top_errors.txt)
host=$(awk 'NR==1{print $2}' top_errors.txt)
printf 'TOTAL_ERRORS=%s\nTOP_HOST=%s\nTEAM_TAG=%s\n' "$total" "$host" "$tag" | sudo tee summary.env
[[ $total == "$(grep -c ' LEVEL=ERROR ' raw_events.log)" && -n $host ]]

```
## 5. Vérification
Résultat reproduit avec `./tp-cli check` sur la VM le 22 décembre 2026.

~~~text
[PASS] M02 (3.0 pts)
~~~

Aucun redémarrage complet de la VM n’a été testé.

## 6. Divulgation IA et références
Nous avons effectué les déploiements, exécuté les scripts et suivi les résultats sur notre machine virtuelle. Nous avons utilisé Codex (GPT-6) pour le diagnostic, la génération des scripts et la rédaction de cette fiche.

Après une difficulté à lancer `tp-cli`, nous avons demandé à Codex de réaliser le TP. Pour M02, la tâche consistait à compter les erreurs par hôte sans inclure les autres niveaux. Codex a proposé et automatisé la procédure de la section 4. Les traces des sections 2 et 5 montrent les résultats obtenus sur la VM. Cette utilisation dépasse le tutorat prévu par le sujet.

Sources internes consultées par Codex — `SUJET.md` et le script de déploiement M02.

Manuel local consulté pour la relecture technique [@local_uniq].
