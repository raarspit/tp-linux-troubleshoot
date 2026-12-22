---
id: "ISSUE-001"
title: "Liens symboliques et fichiers temporaires"
module: "M01-fs-links"
type: "incident"
severity: "high"
status: "closed"
assignee: "CENGIZ EMRE (@emre6909)"
---

# ISSUE-001 — Liens symboliques et fichiers temporaires

## 1. Observations
Début du journal du script de résolution sur la VM.
```text
+ cd /opt/tp-linux/aabc42/m01
+ ls -laR
.:
total 20
drwxr-xr-x 5 root root 4096 déc.  22 11:45 .
drwxr-xr-x 3 root root 4096 déc.  22 11:45 ..
drwxr-xr-x 2 root root 4096 déc.  22 11:45 archive
lrwxrwxrwx 1 root root   20 déc.  22 11:45 current -> releases/v99-missing
lrwxrwxrwx 1 root root   28 déc.  22 11:45 etc_link -> /nonexistent/legacy/app.conf
drwxr-xr-x 4 root root 4096 déc.  22 11:45 releases
drwxr-xr-x 2 root root 4096 déc.  22 11:45 staging

```
## 2. Investigation automatisée

Les deux cibles existent-elles ?

Journal chronologique des commandes et sorties, tentatives interrompues comprises.
```text
+ cd /opt/tp-linux/aabc42/m01
+ ls -laR
.:
total 20
drwxr-xr-x 5 root root 4096 déc.  22 11:45 .
drwxr-xr-x 3 root root 4096 déc.  22 11:45 ..
drwxr-xr-x 2 root root 4096 déc.  22 11:45 archive
lrwxrwxrwx 1 root root   20 déc.  22 11:45 current -> releases/v99-missing
lrwxrwxrwx 1 root root   28 déc.  22 11:45 etc_link -> /nonexistent/legacy/app.conf
drwxr-xr-x 4 root root 4096 déc.  22 11:45 releases
drwxr-xr-x 2 root root 4096 déc.  22 11:45 staging

./archive:
total 8
drwxr-xr-x 2 root root 4096 déc.  22 11:45 .
drwxr-xr-x 5 root root 4096 déc.  22 11:45 ..

./releases:
total 16
drwxr-xr-x 4 root root 4096 déc.  22 11:45 .
drwxr-xr-x 5 root root 4096 déc.  22 11:45 ..
drwxr-xr-x 2 root root 4096 déc.  22 11:45 v1
drwxr-xr-x 2 root root 4096 déc.  22 11:45 v2

./releases/v1:
total 12
drwxr-xr-x 2 root root 4096 déc.  22 11:45 .
drwxr-xr-x 4 root root 4096 déc.  22 11:45 ..
-rw-r--r-- 1 root root   23 déc.  22 11:45 app.conf

./releases/v2:
total 12
drwxr-xr-x 2 root root 4096 déc.  22 11:45 .
drwxr-xr-x 4 root root 4096 déc.  22 11:45 ..
-rw-r--r-- 1 root root   35 déc.  22 11:45 app.conf

./staging:
total 20
drwxr-xr-x 2 root root 4096 déc.  22 11:45 .
drwxr-xr-x 5 root root 4096 déc.  22 11:45 ..
-rw-r--r-- 1 root root   22 déc.  22 11:45 keep.conf
-rw-r--r-- 1 root root   13 déc.  22 11:45 orphan_1.tmp
-rw-r--r-- 1 root root   13 déc.  22 11:45 orphan_2.tmp
+ namei -l current etc_link
f: current
lrwxrwxrwx root root current -> releases/v99-missing
drwxr-xr-x root root   releases
                        v99-missing - Aucun fichier ou dossier de ce nom
f: etc_link
lrwxrwxrwx root root etc_link -> /nonexistent/legacy/app.conf
drwxr-xr-x root root   /
                        nonexistent - Aucun fichier ou dossier de ce nom
+ :
+ test -f releases/v2/app.conf
+ sudo ln -sfnT releases/v2 current
+ sudo ln -sfnT current/app.conf etc_link
+ sudo find staging -maxdepth 1 -type f -name '*.tmp' -print -delete
staging/orphan_2.tmp
staging/orphan_1.tmp
+ namei -l current etc_link
f: current
lrwxrwxrwx root root current -> releases/v2
drwxr-xr-x root root   releases
drwxr-xr-x root root   v2
f: etc_link
lrwxrwxrwx root root etc_link -> current/app.conf
lrwxrwxrwx root root   current -> releases/v2
drwxr-xr-x root root     releases
drwxr-xr-x root root     v2
-rw-r--r-- root root   app.conf
+ [[ current -ef releases/v2 ]]
+ [[ etc_link -ef releases/v2/app.conf ]]
+ [[ -f staging/keep.conf ]]
++ find staging -maxdepth 1 -name '*.tmp'
+ [[ -z '' ]]

```
## 3. Analyse technique

Le premier essai depuis le dossier personnel a donné « commande introuvable ». Après le passage dans le dépôt, `./tp-cli list` a fonctionné. Dans M01, `namei` a ensuite localisé les ruptures dans `v99-missing` et `/nonexistent`. Les deux liens aboutissent désormais à la version v2 et à son fichier de configuration. Le contrôle final retrouve `keep.conf` et aucun fichier temporaire.

## 4. Procédure automatisée
```bash
cd /opt/tp-linux/aabc42/m01
ls -laR
namei -l current etc_link || :
test -f releases/v2/app.conf
sudo ln -sfnT releases/v2 current
sudo ln -sfnT current/app.conf etc_link
sudo find staging -maxdepth 1 -type f -name '*.tmp' -print -delete
namei -l current etc_link
[[ current -ef releases/v2 && etc_link -ef releases/v2/app.conf && -f staging/keep.conf ]]
[[ -z $(find staging -maxdepth 1 -name '*.tmp') ]]

```
## 5. Vérification
Résultat reproduit avec `./tp-cli check` sur la VM le 22 décembre 2026.

~~~text
[PASS] M01 (1.5 pts)
~~~

Aucun redémarrage complet de la VM n’a été testé.

## 6. Divulgation IA et références
Nous avons effectué les déploiements, exécuté les scripts et suivi les résultats sur notre machine virtuelle. Nous avons utilisé Codex (GPT-6) pour le diagnostic, la génération des scripts et la rédaction de cette fiche.

Après une difficulté à lancer `tp-cli`, nous avons demandé à Codex de réaliser le TP. Pour M01, la tâche consistait à retrouver les cibles des deux liens et préserver les fichiers utiles. Codex a proposé et automatisé la procédure de la section 4. Les traces des sections 2 et 5 montrent les résultats obtenus sur la VM. Cette utilisation dépasse le tutorat prévu par le sujet.

Sources internes consultées par Codex — `SUJET.md` et le script de déploiement M01.

Manuel local consulté pour la relecture technique [@local_ln].
