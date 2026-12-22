---
id: "ISSUE-008"
title: "Démarrage du worker système"
module: "M08-systemd"
type: "incident"
severity: "medium"
status: "closed"
assignee: "Haitame ELBARI (@Haitame984)"
---

# ISSUE-008 — Démarrage du worker système

## 1. Observations
Début du journal du script de résolution sur la VM.
```text
+ cd /opt/tp-linux/aabc42/m08
+ unit=tp-worker-aabc.service
+ f=/etc/systemd/system/tp-worker-aabc.service
+ systemctl status --no-pager tp-worker-aabc.service
○ tp-worker-aabc.service - TP Linux Critical Worker (aabc42)
     Loaded: loaded (/etc/systemd/system/tp-worker-aabc.service; disabled; preset: enabled)
     Active: inactive (dead)
+ :
+ journalctl -b -u tp-worker-aabc.service --no-pager -n 15
-- No entries --
+ systemd-analyze verify /etc/systemd/system/tp-worker-aabc.service
tp-worker-aabc.service: Failed to create tp-worker-aabc.service/start: Unit nonexistent-phantom.target not found.
```
## 2. Investigation automatisée

Quels prérequis empêchent le démarrage ?

Journal chronologique des commandes et sorties, tentatives interrompues comprises.
```text
+ cd /opt/tp-linux/aabc42/m08
+ unit=tp-worker-aabc.service
+ f=/etc/systemd/system/tp-worker-aabc.service
+ systemctl status --no-pager tp-worker-aabc.service
○ tp-worker-aabc.service - TP Linux Critical Worker (aabc42)
     Loaded: loaded (/etc/systemd/system/tp-worker-aabc.service; disabled; preset: enabled)
     Active: inactive (dead)
+ :
+ journalctl -b -u tp-worker-aabc.service --no-pager -n 15
-- No entries --
+ systemd-analyze verify /etc/systemd/system/tp-worker-aabc.service
tp-worker-aabc.service: Failed to create tp-worker-aabc.service/start: Unit nonexistent-phantom.target not found.
tp-worker-aabc.service: Command /opt/tp-linux/wrong-path/worker.sh is not executable: Aucun fichier ou dossier de ce nom
+ :
+ id tpops_aabc
uid=1001(tpops_aabc) gid=1002(tpops_aabc) groupes=1002(tpops_aabc),1001(tpaudit_aabc)
+ sudo install -o tpops_aabc -m 0640 /dev/null status.out
+ sudo tee /etc/systemd/system/tp-worker-aabc.service
[Unit]
Description=Worker aabc42
After=local-fs.target

[Service]
Type=simple
User=tpops_aabc
EnvironmentFile=/etc/default/tp-worker-aabc
ExecStart=/opt/tp-linux/aabc42/m08/worker.sh
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
+ systemd-analyze verify /etc/systemd/system/tp-worker-aabc.service
+ sudo systemctl daemon-reload
+ sudo systemctl enable tp-worker-aabc.service
Created symlink /etc/systemd/system/multi-user.target.wants/tp-worker-aabc.service → /etc/systemd/system/tp-worker-aabc.service.
+ sudo systemctl restart tp-worker-aabc.service
+ sleep 2
+ systemctl is-active tp-worker-aabc.service
active
+ sudo grep '^READY:aabc42:.' status.out

```
## 3. Analyse technique

Le journal était vide. La vérification statique a révélé une dépendance absente et un chemin inexistant. L’unité corrigée charge le fichier d’environnement de l’équipe et utilise le compte dédié. Après redémarrage du service, le test privilégié a retrouvé le préfixe READY dans le fichier de statut.

## 4. Procédure automatisée
```bash
cd /opt/tp-linux/aabc42/m08
unit=tp-worker-aabc.service
f=/etc/systemd/system/$unit
systemctl status --no-pager "$unit" || :
journalctl -b -u "$unit" --no-pager -n 15
systemd-analyze verify "$f" || :
id tpops_aabc
sudo install -o tpops_aabc -m 0640 /dev/null status.out
sudo tee "$f" <<'UNIT'
[Unit]
Description=Worker aabc42
After=local-fs.target

[Service]
Type=simple
User=tpops_aabc
EnvironmentFile=/etc/default/tp-worker-aabc
ExecStart=/opt/tp-linux/aabc42/m08/worker.sh
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
UNIT
systemd-analyze verify "$f"
sudo systemctl daemon-reload
sudo systemctl enable "$unit"
sudo systemctl restart "$unit"
sleep 2
systemctl is-active "$unit"
sudo grep '^READY:aabc42:.' status.out >/dev/null

```
## 5. Vérification
Le premier passage de `./tp-cli check` a échoué malgré le succès du test privilégié. Le compte nathan ne pouvait pas lire le fichier de statut. Le second essai a accordé des droits ciblés par ACL [@local_setfacl]. Les deux modules ont été retestés ensemble, donc l’effet de chaque droit n’a pas été isolé.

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
[PASS] M08 (4.5 pts)
~~~

Aucun redémarrage complet de la VM n’a été testé.

## 6. Divulgation IA et références
Nous avons effectué les déploiements, exécuté les scripts et suivi les résultats sur notre machine virtuelle. Nous avons utilisé Codex (GPT-6) pour le diagnostic, la génération des scripts et la rédaction de cette fiche.

Après une difficulté à lancer `tp-cli`, nous avons demandé à Codex de réaliser le TP. Pour M08, la tâche consistait à identifier les obstacles au démarrage puis comprendre pourquoi le contrôle échouait malgré un service actif. Codex a proposé et automatisé la procédure de la section 4. Les traces des sections 2 et 5 montrent les résultats obtenus sur la VM. Cette utilisation dépasse le tutorat prévu par le sujet.

Sources internes consultées par Codex — `SUJET.md` et le script de déploiement M08.

Manuel local consulté pour la relecture technique [@local_systemd_service].
