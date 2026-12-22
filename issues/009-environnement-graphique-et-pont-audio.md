---
id: "ISSUE-009"
title: "Environnement graphique et pont audio"
module: "M09-wayland-pipewire"
type: "incident"
severity: "medium"
status: "closed"
assignee: "Nathan PIOT (@raarspit)"
---

# ISSUE-009 — Environnement graphique et pont audio

## 1. Observations
Début du journal du script de résolution sur la VM.
```text
+ unit=tp-pipewire-bridge-aabc42.service
+ f=/home/nathan/.config/systemd/user/tp-pipewire-bridge-aabc42.service
+ envfile=/home/nathan/.config/environment.d/99-tp-wayland-aabc42.conf
+ cat /home/nathan/.config/environment.d/99-tp-wayland-aabc42.conf
# Configuration session utilisateur corrompue (TP M09)
# TTY et terminal restent pleinement operationnels.
WAYLAND_DISPLAY=wayland-broken-aabc42
XDG_RUNTIME_DIR=/tmp/invalid-runtime-aabc42
+ ls -l /home/nathan/.config/systemd/user/tp-pipewire-bridge-aabc42.service
lrwxrwxrwx 1 nathan nathan 9 déc.  22 12:03 /home/nathan/.config/systemd/user/tp-pipewire-bridge-aabc42.service -> /dev/null
+ systemctl --user status tp-pipewire-bridge-aabc42.service --no-pager
○ tp-pipewire-bridge-aabc42.service
```
## 2. Investigation automatisée

Le masque et les variables empêchent-ils le pont utilisateur de démarrer ?

Journal chronologique des commandes et sorties, tentatives interrompues comprises.
```text
+ unit=tp-pipewire-bridge-aabc42.service
+ f=/home/nathan/.config/systemd/user/tp-pipewire-bridge-aabc42.service
+ envfile=/home/nathan/.config/environment.d/99-tp-wayland-aabc42.conf
+ cat /home/nathan/.config/environment.d/99-tp-wayland-aabc42.conf
# Configuration session utilisateur corrompue (TP M09)
# TTY et terminal restent pleinement operationnels.
WAYLAND_DISPLAY=wayland-broken-aabc42
XDG_RUNTIME_DIR=/tmp/invalid-runtime-aabc42
+ ls -l /home/nathan/.config/systemd/user/tp-pipewire-bridge-aabc42.service
lrwxrwxrwx 1 nathan nathan 9 déc.  22 12:03 /home/nathan/.config/systemd/user/tp-pipewire-bridge-aabc42.service -> /dev/null
+ systemctl --user status tp-pipewire-bridge-aabc42.service --no-pager
○ tp-pipewire-bridge-aabc42.service
     Loaded: masked (Reason: Unit tp-pipewire-bridge-aabc42.service is masked.)
     Active: inactive (dead)
+ :
++ id -u
+ runtime=/run/user/1000
+ [[ /run/user/1000 == \/\r\u\n\/\u\s\e\r\/\1\0\0\0 ]]
+ sed -i '/^WAYLAND_DISPLAY=wayland-broken-aabc42$/d; /^XDG_RUNTIME_DIR=\/tmp\/invalid-runtime-aabc42$/d' /home/nathan/.config/environment.d/99-tp-wayland-aabc42.conf
+ [[ -L /home/nathan/.config/systemd/user/tp-pipewire-bridge-aabc42.service ]]
++ readlink /home/nathan/.config/systemd/user/tp-pipewire-bridge-aabc42.service
+ [[ /dev/null == /dev/null ]]
+ systemctl --user unmask tp-pipewire-bridge-aabc42.service
Removed "/home/nathan/.config/systemd/user/tp-pipewire-bridge-aabc42.service".
+ [[ ! -L /home/nathan/.config/systemd/user/tp-pipewire-bridge-aabc42.service ]]
+ sed '/^Environment=XDG_RUNTIME_DIR=/d; /^Type=oneshot$/a RemainAfterExit=yes' /home/nathan/.config/systemd/user/tp-pipewire-bridge-aabc42.service.broken
+ systemctl --user daemon-reload
+ systemctl --user enable tp-pipewire-bridge-aabc42.service
Created symlink /home/nathan/.config/systemd/user/default.target.wants/tp-pipewire-bridge-aabc42.service → /home/nathan/.config/systemd/user/tp-pipewire-bridge-aabc42.service.
+ systemctl --user restart tp-pipewire-bridge-aabc42.service
+ systemctl --user is-active tp-pipewire-bridge-aabc42.service pipewire.service
active
active
+ wpctl status
PipeWire 'pipewire-0' [1.0.5, nathan@VirtualBox-3de001e8, cookie masqué]
 └─ Clients:
        32. pipewire                            [1.0.5, nathan@VirtualBox-3de001e8, pid:1259]
        34. WirePlumber                         [1.0.5, nathan@VirtualBox-3de001e8, pid:1258]
        35. WirePlumber [export]                [1.0.5, nathan@VirtualBox-3de001e8, pid:1258]
        50. xdg-desktop-portal                  [1.0.5, nathan@VirtualBox-3de001e8, pid:1505]
        51. GNOME Volume Control Media Keys     [1.0.5, nathan@VirtualBox-3de001e8, pid:1722]
        52. elementary OS Audio Settings        [1.0.5, nathan@VirtualBox-3de001e8, pid:1703]
        53. io.elementary.wingpanel             [1.0.5, nathan@VirtualBox-3de001e8, pid:1703]
        60. wpctl                               [1.0.5, nathan@VirtualBox-3de001e8, pid:10722]

Audio
 ├─ Devices:
 │      42. Built-in Audio                      [alsa]
 │  
 ├─ Sinks:
 │  *   47. Built-in Audio Stéréo analogique  [vol: 0.40]
 │  
 ├─ Sink endpoints:
 │  
 ├─ Sources:
 │  *   48. Built-in Audio Stéréo analogique  [vol: 1.00]
 │  
 ├─ Source endpoints:
 │  
 └─ Streams:

Video
 ├─ Devices:
 │  
 ├─ Sinks:
 │  
 ├─ Sink endpoints:
 │  
 ├─ Sources:
 │  
 ├─ Source endpoints:
 │  
 └─ Streams:

Settings
 └─ Default Configured Node Names:
++ systemctl --user show -p InvocationID --value tp-pipewire-bridge-aabc42.service
+ inv=1f50f56ddf054b9db1dfbc280ec2af31
+ [[ -n 1f50f56ddf054b9db1dfbc280ec2af31 ]]
++ journalctl --user _SYSTEMD_INVOCATION_ID=1f50f56ddf054b9db1dfbc280ec2af31 -o cat --no-pager
++ grep -Fx PIPEWIRE_OK_aabc42
+ result=PIPEWIRE_OK_aabc42
+ printf 'XDG_RUNTIME_DIR=%s\n%s\n' /run/user/1000 PIPEWIRE_OK_aabc42
+ sudo tee /opt/tp-linux/aabc42/m09/session_check.txt
XDG_RUNTIME_DIR=/run/user/1000
PIPEWIRE_OK_aabc42

```
## 3. Analyse technique

Le lien vers `/dev/null` masquait le pont utilisateur. La configuration imposait aussi des chemins invalides. Après retrait des surcharges et réactivation du pont, le journal de cette exécution contient `PIPEWIRE_OK_aabc42` et `wpctl status` a pu interroger PipeWire. La session observée était X11. Une connexion Wayland reste à tester.

## 4. Procédure automatisée
```bash
unit=tp-pipewire-bridge-aabc42.service
f="$HOME/.config/systemd/user/$unit"
envfile="$HOME/.config/environment.d/99-tp-wayland-aabc42.conf"
cat "$envfile"
ls -l "$f"
systemctl --user status "$unit" --no-pager || :
runtime="/run/user/$(id -u)"
[[ $XDG_RUNTIME_DIR == "$runtime" ]]
sed -i '/^WAYLAND_DISPLAY=wayland-broken-aabc42$/d; /^XDG_RUNTIME_DIR=\/tmp\/invalid-runtime-aabc42$/d' "$envfile"
if [[ -L $f && $(readlink "$f") == /dev/null ]]; then
  systemctl --user unmask "$unit"
fi
[[ ! -L $f ]]
sed '/^Environment=XDG_RUNTIME_DIR=/d; /^Type=oneshot$/a RemainAfterExit=yes' "$f.broken" > "$f"
systemctl --user daemon-reload
systemctl --user enable "$unit"
systemctl --user restart "$unit"
systemctl --user is-active "$unit" pipewire.service
wpctl status
inv=$(systemctl --user show -p InvocationID --value "$unit")
[[ -n $inv ]]
result=$(journalctl --user "_SYSTEMD_INVOCATION_ID=$inv" -o cat --no-pager | grep -Fx PIPEWIRE_OK_aabc42)
printf 'XDG_RUNTIME_DIR=%s\n%s\n' "$XDG_RUNTIME_DIR" "$result" | sudo tee /opt/tp-linux/aabc42/m09/session_check.txt

```
## 5. Vérification
Résultat reproduit avec `./tp-cli check` sur la VM le 22 décembre 2026.

~~~text
[PASS] M09 (4.5 pts)
~~~

Aucun redémarrage complet de la VM n’a été testé.

## 6. Divulgation IA et références
Nous avons effectué les déploiements, exécuté les scripts et suivi les résultats sur notre machine virtuelle. Nous avons utilisé Codex (GPT-6) pour le diagnostic, la génération des scripts et la rédaction de cette fiche.

Après une difficulté à lancer `tp-cli`, nous avons demandé à Codex de réaliser le TP. Pour M09, la tâche consistait à distinguer un service masqué d’un problème d’environnement de session. Codex a proposé et automatisé la procédure de la section 4. Les traces des sections 2 et 5 montrent les résultats obtenus sur la VM. Cette utilisation dépasse le tutorat prévu par le sujet.

Sources internes consultées par Codex — `SUJET.md` et le script de déploiement M09.

Manuel local consulté pour la relecture technique [@local_environment_d].
