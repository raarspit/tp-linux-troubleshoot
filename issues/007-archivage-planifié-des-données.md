---
id: "ISSUE-007"
title: "Archivage planifié des données"
module: "M07-bash-cron"
type: "automation"
severity: "medium"
status: "closed"
assignee: "CENGIZ EMRE (@emre6909)"
---

# ISSUE-007 — Archivage planifié des données

## 1. Observations
Début du journal du script de résolution sur la VM.
```text
+ cd /opt/tp-linux/aabc42/m07
+ ls -la source_data backups
backups:
total 8
drwxr-xr-x 2 root root 4096 déc.  22 12:03 .
drwxr-xr-x 4 root root 4096 déc.  22 12:03 ..

source_data:
total 16
drwxr-xr-x 2 root root 4096 déc.  22 12:03 .
drwxr-xr-x 4 root root 4096 déc.  22 12:03 ..
-rw-r--r-- 1 root root   25 déc.  22 12:03 config.ini
```
## 2. Investigation automatisée

La sauvegarde dépend-elle de l’environnement interactif ?

Journal chronologique des commandes et sorties, tentatives interrompues comprises.
```text
+ cd /opt/tp-linux/aabc42/m07
+ ls -la source_data backups
backups:
total 8
drwxr-xr-x 2 root root 4096 déc.  22 12:03 .
drwxr-xr-x 4 root root 4096 déc.  22 12:03 ..

source_data:
total 16
drwxr-xr-x 2 root root 4096 déc.  22 12:03 .
drwxr-xr-x 4 root root 4096 déc.  22 12:03 ..
-rw-r--r-- 1 root root   25 déc.  22 12:03 config.ini
-rw-r--r-- 1 root root   16 déc.  22 12:03 state.dat
+ sudo tee tp-backup-aabc.sh
#!/usr/bin/env bash
set -euo pipefail
export PATH=/usr/bin:/bin
umask 077
cd /opt/tp-linux/aabc42/m07
exec >>backup.log 2>&1
trap 'echo "Échec $(date -Is)"' ERR
file="backups/data-$(date +%Y%m%d-%H%M%S)-$$.tar.gz"
tar -czf "$file" source_data/
tar -tzf "$file"
echo "OK $(date -Is) $file"
+ sudo chmod 0750 tp-backup-aabc.sh
+ sudo bash -n tp-backup-aabc.sh
+ sudo env -i /opt/tp-linux/aabc42/m07/tp-backup-aabc.sh
+ sudo tail backup.log
source_data/
source_data/config.ini
source_data/state.dat
OK 2026-12-22T12:03:39+01:00 backups/data-20261222-120339-9635.tar.gz
+ echo '15 3 * * * root /opt/tp-linux/aabc42/m07/tp-backup-aabc.sh'
+ sudo tee /etc/cron.d/tp-backup-aabc
15 3 * * * root /opt/tp-linux/aabc42/m07/tp-backup-aabc.sh
+ sudo chmod 0644 /etc/cron.d/tp-backup-aabc
+ systemctl is-active cron
active

```
## 3. Analyse technique

Le script fixe son répertoire de travail et son PATH. Lancé avec un environnement vide, il a créé une archive contenant `config.ini` et `state.dat`. Cette exécution manuelle ne confirme pas encore le déclenchement de cron à 3 h 15.

## 4. Procédure automatisée
```bash
cd /opt/tp-linux/aabc42/m07
ls -la source_data backups
sudo tee tp-backup-aabc.sh <<'SCRIPT'
#!/usr/bin/env bash
set -euo pipefail
export PATH=/usr/bin:/bin
umask 077
cd /opt/tp-linux/aabc42/m07
exec >>backup.log 2>&1
trap 'echo "Échec $(date -Is)"' ERR
file="backups/data-$(date +%Y%m%d-%H%M%S)-$$.tar.gz"
tar -czf "$file" source_data/
tar -tzf "$file"
echo "OK $(date -Is) $file"
SCRIPT
sudo chmod 0750 tp-backup-aabc.sh
sudo bash -n tp-backup-aabc.sh
sudo env -i "$PWD/tp-backup-aabc.sh"
sudo tail backup.log
echo "15 3 * * * root $PWD/tp-backup-aabc.sh" | sudo tee /etc/cron.d/tp-backup-aabc
sudo chmod 0644 /etc/cron.d/tp-backup-aabc
systemctl is-active cron

```
## 5. Vérification
Le premier passage de `./tp-cli check` a échoué malgré le succès du test privilégié. Le compte nathan ne pouvait pas lire le script ni le journal de sauvegarde. Le second essai a accordé des droits ciblés par ACL [@local_setfacl]. Les deux modules ont été retestés ensemble, donc l’effet de chaque droit n’a pas été isolé.

~~~bash
#!/bin/bash
set -euo pipefail
cd "$HOME/tp-linux-troubleshoot"
[[ $(id -un) == nathan ]]
base=/opt/tp-linux/aabc42
files=("$base/m07/tp-backup-aabc.sh" "$base/m07/backup.log" "$base/m08/status.out")
for f in "${files[@]}"; do [[ -f $f && ! -L $f ]]; done
backup=$(mktemp "$HOME/tp-parcours/permissions.XXXXXX")
getfacl -p "${files[@]}" > "$backup"
echo "Permissions initiales enregistrées dans $backup"
sudo setfacl -m u:nathan:rx "${files[0]}"
sudo setfacl -m u:nathan:r "${files[1]}" "${files[2]}"
./tp-cli check | tee "$HOME/tp-parcours/retest.log"
~~~

Résultat reproduit avec `./tp-cli check` sur la VM le 22 décembre 2026.

~~~text
[PASS] M07 (3.0 pts)
~~~

Aucun redémarrage complet de la VM n’a été testé.

## 6. Divulgation IA et références
Nous avons effectué les déploiements, exécuté les scripts et suivi les résultats sur notre machine virtuelle. Nous avons utilisé Codex (GPT-6) pour le diagnostic, la génération des scripts et la rédaction de cette fiche.

Après une difficulté à lancer `tp-cli`, nous avons demandé à Codex de réaliser le TP. Pour M07, la tâche consistait à tester la sauvegarde hors du terminal puis expliquer le premier échec du contrôle. Codex a proposé et automatisé la procédure de la section 4. Les traces des sections 2 et 5 montrent les résultats obtenus sur la VM. Cette utilisation dépasse le tutorat prévu par le sujet.

Sources internes consultées par Codex — `SUJET.md` et le script de déploiement M07.

Manuel local consulté pour la relecture technique [@local_setfacl].
