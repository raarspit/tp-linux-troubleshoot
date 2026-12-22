---
id: "ISSUE-003"
title: "Isolation du processus runaway"
module: "M03-processes"
type: "performance"
severity: "medium"
status: "closed"
assignee: "Nathan PIOT (@raarspit)"
---

# ISSUE-003 — Isolation du processus runaway

## 1. Observations
Début du journal du script de résolution sur la VM.
```text
+ cd /opt/tp-linux/aabc42/m03
++ cat runaway.pid
+ p=7314
++ cat keeper.pid
+ k=7322
+ [[ 7314 =~ ^[1-9][0-9]+$ ]]
+ [[ 7322 =~ ^[1-9][0-9]+$ ]]
+ [[ 7314 != \7\3\2\2 ]]
+ ps -p 7314,7322 -o pid,user,ni,pcpu,args
    PID USER      NI %CPU COMMAND
   7314 nathan     0  0.0 bash /opt/tp-linux/aabc42/m03/runaway_aabc42.sh /opt/tp-linux/aabc42/m03/runaway.log
   7322 nathan     0  0.0 bash /opt/tp-linux/aabc42/m03/worker_keep_aabc42.sh
```
## 2. Investigation automatisée

Quel PID écrit dans le journal ?

Journal chronologique des commandes et sorties, tentatives interrompues comprises.
```text
+ cd /opt/tp-linux/aabc42/m03
++ cat runaway.pid
+ p=7314
++ cat keeper.pid
+ k=7322
+ [[ 7314 =~ ^[1-9][0-9]+$ ]]
+ [[ 7322 =~ ^[1-9][0-9]+$ ]]
+ [[ 7314 != \7\3\2\2 ]]
+ ps -p 7314,7322 -o pid,user,ni,pcpu,args
    PID USER      NI %CPU COMMAND
   7314 nathan     0  0.0 bash /opt/tp-linux/aabc42/m03/runaway_aabc42.sh /opt/tp-linux/aabc42/m03/runaway.log
   7322 nathan     0  0.0 bash /opt/tp-linux/aabc42/m03/worker_keep_aabc42.sh
+ grep -Fxzq /opt/tp-linux/aabc42/m03/worker_keep_aabc42.sh /proc/7322/cmdline
+ [[ -e /proc/7314 ]]
+ grep -Fxzq /opt/tp-linux/aabc42/m03/runaway_aabc42.sh /proc/7314/cmdline
+ kill -TERM 7314
+ sleep 3
+ [[ ! -e /proc/7314 ]]
+ printf 'PID=%s\nSIGNAL=SIGTERM\n' 7314
+ sudo tee postmortem.txt
PID=7314
SIGNAL=SIGTERM
+ test -s postmortem.txt
+ ps -p 7322 -o pid,args
    PID COMMAND
   7322 bash /opt/tp-linux/aabc42/m03/worker_keep_aabc42.sh

```
## 3. Analyse technique

La mesure instantanée indiquait 0,0 % de CPU pour les deux processus. Ce critère seul ne permettait pas de trancher. Les chemins lus dans `/proc` ont identifié le PID 7314 comme cible. Trois secondes après SIGTERM, ce PID avait disparu et le worker 7322 était encore présent.

## 4. Procédure automatisée
```bash
cd /opt/tp-linux/aabc42/m03
p=$(cat runaway.pid)
k=$(cat keeper.pid)
[[ $p =~ ^[1-9][0-9]+$ && $k =~ ^[1-9][0-9]+$ && $p != "$k" ]]
ps -p "$p,$k" -o pid,user,ni,pcpu,args
grep -Fxzq "$PWD/worker_keep_aabc42.sh" "/proc/$k/cmdline"
if [[ -e /proc/$p ]]; then
  grep -Fxzq "$PWD/runaway_aabc42.sh" "/proc/$p/cmdline"
  kill -TERM "$p"
  sleep 3
  [[ ! -e /proc/$p ]]
  printf 'PID=%s\nSIGNAL=SIGTERM\n' "$p" | sudo tee postmortem.txt
fi
test -s postmortem.txt
ps -p "$k" -o pid,args

```
## 5. Vérification
Résultat reproduit avec `./tp-cli check` sur la VM le 22 décembre 2026.

~~~text
[PASS] M03 (3.0 pts)
~~~

Aucun redémarrage complet de la VM n’a été testé.

## 6. Divulgation IA et références
Nous avons effectué les déploiements, exécuté les scripts et suivi les résultats sur notre machine virtuelle. Nous avons utilisé Codex (GPT-6) pour le diagnostic, la génération des scripts et la rédaction de cette fiche.

Après une difficulté à lancer `tp-cli`, nous avons demandé à Codex de réaliser le TP. Pour M03, la tâche consistait à distinguer les deux processus Bash avant tout arrêt. Codex a proposé et automatisé la procédure de la section 4. Les traces des sections 2 et 5 montrent les résultats obtenus sur la VM. Cette utilisation dépasse le tutorat prévu par le sujet.

Sources internes consultées par Codex — `SUJET.md` et le script de déploiement M03.

Manuel local consulté pour la relecture technique [@local_kill].
