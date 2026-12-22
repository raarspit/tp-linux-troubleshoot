---
id: "ISSUE-004"
title: "Droits du groupe et authentification dédiée"
module: "M04-users-pam"
type: "security-pam"
severity: "medium"
status: "closed"
assignee: "CENGIZ EMRE (@emre6909)"
---

# ISSUE-004 — Droits du groupe et authentification dédiée

## 1. Observations
Début du journal du script de résolution sur la VM.
```text
+ cd /opt/tp-linux/aabc42/m04
+ f=/etc/pam.d/tp-gate-aabc42
+ stat -c '%a %U %G %n' shared_drop bin/helper_tool secrets/vault.key
777 root tpaudit_aabc shared_drop
4755 root root bin/helper_tool
644 root tpaudit_aabc secrets/vault.key
+ cat /etc/pam.d/tp-gate-aabc42
#%PAM-1.0
# Service PAM dedie au TP (equipe aabc42) — NE PAS modifier common-auth
auth requisite pam_deny.so
auth sufficient pam_unix.so
account required pam_permit.so
```
## 2. Investigation automatisée

Quels accès sont trop larges et quelle règle interrompt PAM ?

Journal chronologique des commandes et sorties, tentatives interrompues comprises.
```text
+ cd /opt/tp-linux/aabc42/m04
+ f=/etc/pam.d/tp-gate-aabc42
+ stat -c '%a %U %G %n' shared_drop bin/helper_tool secrets/vault.key
777 root tpaudit_aabc shared_drop
4755 root root bin/helper_tool
644 root tpaudit_aabc secrets/vault.key
+ cat /etc/pam.d/tp-gate-aabc42
#%PAM-1.0
# Service PAM dedie au TP (equipe aabc42) — NE PAS modifier common-auth
auth requisite pam_deny.so
auth sufficient pam_unix.so
account required pam_permit.so
session required pam_unix.so
+ sudo chmod 3770 shared_drop
+ sudo chmod 0750 bin/helper_tool
+ sudo chmod 0640 secrets/vault.key
+ sudo sed -i '/^auth requisite pam_deny\.so$/d;s/^auth sufficient pam_unix\.so$/auth required pam_unix.so/' /etc/pam.d/tp-gate-aabc42
+ grep -Fx 'auth required pam_unix.so' /etc/pam.d/tp-gate-aabc42
auth required pam_unix.so
+ stat -c '%a %U %G %n' shared_drop bin/helper_tool secrets/vault.key
3770 root tpaudit_aabc shared_drop
750 root root bin/helper_tool
640 root tpaudit_aabc secrets/vault.key
+ sudo -u tpops_aabc test -w shared_drop
+ sudo -u nobody test '!' -r secrets/vault.key

```
## 3. Analyse technique

Le bit SGID transmet le groupe du répertoire aux nouveaux fichiers. Le sticky bit limite la suppression et le renommage des fichiers d’autrui. Le compte du TP peut écrire dans le répertoire et `nobody` ne peut pas lire la clé. Dans la pile PAM dédiée, la règle de refus interrompait le traitement avant `pam_unix`. Le test d’authentification interactif reste à faire.

## 4. Procédure automatisée
```bash
cd /opt/tp-linux/aabc42/m04
f=/etc/pam.d/tp-gate-aabc42
stat -c '%a %U %G %n' shared_drop bin/helper_tool secrets/vault.key
cat "$f"
sudo chmod 3770 shared_drop
sudo chmod 0750 bin/helper_tool
sudo chmod 0640 secrets/vault.key
sudo sed -i '/^auth requisite pam_deny\.so$/d;s/^auth sufficient pam_unix\.so$/auth required pam_unix.so/' "$f"
grep -Fx 'auth required pam_unix.so' "$f"
stat -c '%a %U %G %n' shared_drop bin/helper_tool secrets/vault.key
sudo -u tpops_aabc test -w shared_drop
sudo -u nobody test ! -r secrets/vault.key

```
## 5. Vérification
Résultat reproduit avec `./tp-cli check` sur la VM le 22 décembre 2026.

~~~text
[PASS] M04 (4.5 pts)
~~~

Aucun redémarrage complet de la VM n’a été testé.

## 6. Divulgation IA et références
Nous avons effectué les déploiements, exécuté les scripts et suivi les résultats sur notre machine virtuelle. Nous avons utilisé Codex (GPT-6) pour le diagnostic, la génération des scripts et la rédaction de cette fiche.

Après une difficulté à lancer `tp-cli`, nous avons demandé à Codex de réaliser le TP. Pour M04, la tâche consistait à limiter les droits du répertoire partagé et repérer le refus PAM. Codex a proposé et automatisé la procédure de la section 4. Les traces des sections 2 et 5 montrent les résultats obtenus sur la VM. Cette utilisation dépasse le tutorat prévu par le sujet.

Sources internes consultées par Codex — `SUJET.md` et le script de déploiement M04.

Manuel local consulté pour la relecture technique [@local_chmod].
