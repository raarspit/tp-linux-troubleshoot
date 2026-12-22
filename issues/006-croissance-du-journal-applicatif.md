---
id: "ISSUE-006"
title: "Croissance du journal applicatif"
module: "M06-logs-rotate"
type: "incident"
severity: "medium"
status: "closed"
assignee: "Nathan PIOT (@raarspit)"
---

# ISSUE-006 — Croissance du journal applicatif

## 1. Observations
Début du journal du script de résolution sur la VM.
```text
+ f=/var/log/tp-noisy-aabc/app.log
+ rule=/etc/logrotate.d/tp-noisy-aabc
+ ls -lh /var/log/tp-noisy-aabc/app.log
-rw-r--r-- 1 root root 53K déc.  22 12:03 /var/log/tp-noisy-aabc/app.log
+ [[ -s /var/log/tp-noisy-aabc/app.log ]]
+ grep -oE 'ERR_DISK_FLOOD_[[:alnum:]_]+' /var/log/tp-noisy-aabc/app.log
+ sort -u
+ sudo tee /opt/tp-linux/aabc42/m06/diagnosis.txt
ERR_DISK_FLOOD_aabc42
+ sudo tee /etc/logrotate.d/tp-noisy-aabc
/var/log/tp-noisy-aabc/app.log {
    daily
```
## 2. Investigation automatisée

Quel événement critique se distingue du bruit DEBUG ?

Journal chronologique des commandes et sorties, tentatives interrompues comprises.
```text
+ f=/var/log/tp-noisy-aabc/app.log
+ rule=/etc/logrotate.d/tp-noisy-aabc
+ ls -lh /var/log/tp-noisy-aabc/app.log
-rw-r--r-- 1 root root 53K déc.  22 12:03 /var/log/tp-noisy-aabc/app.log
+ [[ -s /var/log/tp-noisy-aabc/app.log ]]
+ grep -oE 'ERR_DISK_FLOOD_[[:alnum:]_]+' /var/log/tp-noisy-aabc/app.log
+ sort -u
+ sudo tee /opt/tp-linux/aabc42/m06/diagnosis.txt
ERR_DISK_FLOOD_aabc42
+ sudo tee /etc/logrotate.d/tp-noisy-aabc
/var/log/tp-noisy-aabc/app.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    copytruncate
}
+ sudo logrotate -d /etc/logrotate.d/tp-noisy-aabc
warning: logrotate in debug mode does nothing except printing debug messages!  Consider using verbose mode (-v) instead if this is not what you want.

reading config file /etc/logrotate.d/tp-noisy-aabc
Reading state from file: /var/lib/logrotate/status
Allocating hash table for state file, size 64 entries
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state
Creating new state

Handling 1 logs

rotating pattern: /var/log/tp-noisy-aabc/app.log  after 1 days (7 rotations)
empty log files are not rotated, old logs are removed
considering log /var/log/tp-noisy-aabc/app.log
Creating new state
  Now: 2026-12-22 12:03
  Last rotated at 2026-12-22 12:00
  log does not need rotating (log has already been rotated)
+ sudo logrotate -f /etc/logrotate.d/tp-noisy-aabc
+ ls -lh /var/log/tp-noisy-aabc/app.log /var/log/tp-noisy-aabc/app.log.1.gz
-rw-r--r-- 1 root root    0 déc.  22 12:03 /var/log/tp-noisy-aabc/app.log
-rw-r--r-- 1 root root 3,1K déc.  22 12:03 /var/log/tp-noisy-aabc/app.log.1.gz
+ sudo zgrep ERR_DISK_FLOOD_ /var/log/tp-noisy-aabc/app.log.1.gz
2026-12-10T08:15:00Z [CRITICAL] worker=tp-noisy-aabc code=ERR_DISK_FLOOD_aabc42 msg="Unbounded log growth detected"

```
## 3. Analyse technique

La simulation signalait qu’aucune rotation immédiate n’était due. Après la rotation forcée, `zgrep` a retrouvé `ERR_DISK_FLOOD_aabc42` dans l’archive compressée. La règle conserve sept archives. Avec `copytruncate`, des écritures peuvent se perdre entre copie et troncature. La cause du volume de messages reste à traiter côté application.

## 4. Procédure automatisée
```bash
f=/var/log/tp-noisy-aabc/app.log
rule=/etc/logrotate.d/tp-noisy-aabc
ls -lh "$f"
if [[ -s $f ]]; then
  grep -oE 'ERR_DISK_FLOOD_[[:alnum:]_]+' "$f" | sort -u | sudo tee /opt/tp-linux/aabc42/m06/diagnosis.txt
fi
sudo tee "$rule" <<'RULE'
/var/log/tp-noisy-aabc/app.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    copytruncate
}
RULE
sudo logrotate -d "$rule"
sudo logrotate -f "$rule"
ls -lh "$f"*
sudo zgrep 'ERR_DISK_FLOOD_' "$f.1.gz"

```
## 5. Vérification
Résultat reproduit avec `./tp-cli check` sur la VM le 22 décembre 2026.

~~~text
[PASS] M06 (3.0 pts)
~~~

Aucun redémarrage complet de la VM n’a été testé.

## 6. Divulgation IA et références
Nous avons effectué les déploiements, exécuté les scripts et suivi les résultats sur notre machine virtuelle. Nous avons utilisé Codex (GPT-6) pour le diagnostic, la génération des scripts et la rédaction de cette fiche.

Après une difficulté à lancer `tp-cli`, nous avons demandé à Codex de réaliser le TP. Pour M06, la tâche consistait à isoler l’erreur critique et vérifier la rotation. Codex a proposé et automatisé la procédure de la section 4. Les traces des sections 2 et 5 montrent les résultats obtenus sur la VM. Cette utilisation dépasse le tutorat prévu par le sujet.

Sources internes consultées par Codex — `SUJET.md` et le script de déploiement M06.

Manuel local consulté pour la relecture technique [@local_logrotate].
