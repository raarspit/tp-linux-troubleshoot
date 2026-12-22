---
id: "ISSUE-005"
title: "Serveur HTTP de l’équipe"
module: "M05-web-nginx"
type: "build-deployment"
severity: "medium"
status: "closed"
assignee: "Haitame ELBARI (@Haitame984)"
---

# ISSUE-005 — Serveur HTTP de l’équipe

## 1. Observations
Début du journal du script de résolution sur la VM.
```text
+ cd /var/www/tp-aabc42
+ ls -la
total 12
drwxrwxrwx 2 root root 4096 déc.  22 12:02 .
drwxr-xr-x 3 root root 4096 déc.  22 12:02 ..
-rw-rw-rw- 1 root root  201 déc.  22 12:02 index.html
+ sudo chmod 755 .
+ sudo chmod 644 index.html
+ command -v nginx
+ sudo apt-get install -y nginx
Lecture des listes de paquets…
Construction de l'arbre des dépendances…
```
## 2. Investigation automatisée

La racine HTTP est-elle protégée et desservie sur le port attendu ?

Journal chronologique des commandes et sorties, tentatives interrompues comprises.
```text
+ cd /var/www/tp-aabc42
+ ls -la
total 12
drwxrwxrwx 2 root root 4096 déc.  22 12:02 .
drwxr-xr-x 3 root root 4096 déc.  22 12:02 ..
-rw-rw-rw- 1 root root  201 déc.  22 12:02 index.html
+ sudo chmod 755 .
+ sudo chmod 644 index.html
+ command -v nginx
+ sudo apt-get install -y nginx
Lecture des listes de paquets…
Construction de l'arbre des dépendances…
Lecture des informations d'état…
Le paquet suivant a été installé automatiquement et n'est plus nécessaire :
  libwoff1
Veuillez utiliser « sudo apt autoremove » pour le supprimer.
Les paquets supplémentaires suivants seront installés : 
  nginx-common
Paquets suggérés :
  fcgiwrap nginx-doc
Les NOUVEAUX paquets suivants seront installés :
  nginx nginx-common
0 mis à jour, 2 nouvellement installés, 0 à enlever et 234 non mis à jour.
Il est nécessaire de prendre 572 ko dans les archives.
Après cette opération, 1 604 ko d'espace disque supplémentaires seront utilisés.
Réception de :1 http://security.ubuntu.com/ubuntu noble-security/main amd64 nginx-common all 1.24.0-2ubuntu7.23 [46,4 kB]
Réception de :2 http://security.ubuntu.com/ubuntu noble-security/main amd64 nginx amd64 1.24.0-2ubuntu7.23 [526 kB]
Préconfiguration des paquets...
572 ko réceptionnés en 0s (1 508 ko/s)
Sélection du paquet nginx-common précédemment désélectionné.
(Lecture de la base de données... 
(Lecture de la base de données... 5%
(Lecture de la base de données... 10%
(Lecture de la base de données... 15%
(Lecture de la base de données... 20%
(Lecture de la base de données... 25%
(Lecture de la base de données... 30%
(Lecture de la base de données... 35%
(Lecture de la base de données... 40%
(Lecture de la base de données... 45%
(Lecture de la base de données... 50%
(Lecture de la base de données... 55%
(Lecture de la base de données... 60%
(Lecture de la base de données... 65%
(Lecture de la base de données... 70%
(Lecture de la base de données... 75%
(Lecture de la base de données... 80%
(Lecture de la base de données... 85%
(Lecture de la base de données... 90%
(Lecture de la base de données... 95%
(Lecture de la base de données... 100%
(Lecture de la base de données... 165986 fichiers et répertoires déjà installés.)
Préparation du dépaquetage de .../nginx-common_1.24.0-2ubuntu7.23_all.deb ...
Dépaquetage de nginx-common (1.24.0-2ubuntu7.23) ...
Sélection du paquet nginx précédemment désélectionné.
Préparation du dépaquetage de .../nginx_1.24.0-2ubuntu7.23_amd64.deb ...
Dépaquetage de nginx (1.24.0-2ubuntu7.23) ...
Paramétrage de nginx-common (1.24.0-2ubuntu7.23) ...
Created symlink /etc/systemd/system/multi-user.target.wants/nginx.service → /usr/lib/systemd/system/nginx.service.

Paramétrage de nginx (1.24.0-2ubuntu7.23) ...
 * Upgrading binary nginx        
[ OK ]
Traitement des actions différées (« triggers ») pour man-db (2.12.0-4build2) ...
Traitement des actions différées (« triggers ») pour ufw (0.36.2-6) ...
+ f=/etc/nginx/sites-available/tp-aabc42.conf
+ sudo tee /etc/nginx/sites-available/tp-aabc42.conf
server {
    listen 8608;
    server_name localhost;
    root /var/www/tp-aabc42;
    index index.html;
}
+ sudo ln -sfnT /etc/nginx/sites-available/tp-aabc42.conf /etc/nginx/sites-enabled/tp-aabc42.conf
+ sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
+ sudo systemctl enable --now nginx
Synchronizing state of nginx.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable nginx
+ sudo systemctl reload nginx
+ python3 -c 'import urllib.request as u; r=u.urlopen("http://127.0.0.1:8608/",timeout=5); print(r.status); assert r.status==200 and b"aabc42" in r.read()'
200

```
## 3. Analyse technique

Au déploiement, tout utilisateur pouvait modifier la page. Les modes 0755 pour le répertoire et 0644 pour la page réservent l’écriture au propriétaire. Après le contrôle de syntaxe et le rechargement de Nginx, la requête HTTP a renvoyé 200 et le contenu portait l’identifiant aabc42.

## 4. Procédure automatisée
```bash
cd /var/www/tp-aabc42
ls -la
sudo chmod 755 .
sudo chmod 644 index.html
if ! command -v nginx; then sudo apt-get install -y nginx; fi
f=/etc/nginx/sites-available/tp-aabc42.conf
sudo tee "$f" <<'NGINX'
server {
    listen 8608;
    server_name localhost;
    root /var/www/tp-aabc42;
    index index.html;
}
NGINX
sudo ln -sfnT "$f" /etc/nginx/sites-enabled/tp-aabc42.conf
sudo nginx -t
sudo systemctl enable --now nginx
sudo systemctl reload nginx
python3 -c 'import urllib.request as u; r=u.urlopen("http://127.0.0.1:8608/",timeout=5); print(r.status); assert r.status==200 and b"aabc42" in r.read()'

```
## 5. Vérification
Résultat reproduit avec `./tp-cli check` sur la VM le 22 décembre 2026.

~~~text
[PASS] M05 (3.0 pts)
~~~

Aucun redémarrage complet de la VM n’a été testé.

## 6. Divulgation IA et références
Nous avons effectué les déploiements, exécuté les scripts et suivi les résultats sur notre machine virtuelle. Nous avons utilisé Codex (GPT-6) pour le diagnostic, la génération des scripts et la rédaction de cette fiche.

Après une difficulté à lancer `tp-cli`, nous avons demandé à Codex de réaliser le TP. Pour M05, la tâche consistait à servir la page de l’équipe sur le port 8608 avec des droits restreints. Codex a proposé et automatisé la procédure de la section 4. Les traces des sections 2 et 5 montrent les résultats obtenus sur la VM. Cette utilisation dépasse le tutorat prévu par le sujet.

Sources internes consultées par Codex — `SUJET.md` et le script de déploiement M05.

Manuel local consulté pour la relecture technique [@local_nginx].
