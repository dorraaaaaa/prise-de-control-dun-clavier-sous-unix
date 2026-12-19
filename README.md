# Reconnaissance et partage du clavier sous Unix

## 1. Présentation du projet

Ce projet a été réalisé dans le cadre du module **Système d'exploitation**, à l'Université des Sciences et de la Technologie Houari Boumediene (USTHB).

Il porte sur la reconnaissance des périphériques d'une machine sous Linux et sur la mise en place d'un mécanisme de partage du clavier entre deux machines.

Le projet est organisé autour de deux parties :

- **Partie 1 — Reconnaissance des périphériques :** identification et consultation des caractéristiques des périphériques détectés par Linux.
- **Partie 2 — Partage du clavier :** transmission des événements d'un clavier physique vers une deuxième machine à l'aide d'une architecture client-serveur.

La deuxième partie est implémentée en langage C dans le fichier `kbshare.c`.

## 2. Environnement de travail

Le projet a été conçu et testé dans un environnement composé de deux machines virtuelles Ubuntu sous VirtualBox.

| Machine | Rôle | Adresse IP |
|---|---|---|
| PC 1 | Client : clavier physique | `192.168.56.103` |
| PC 2 | Serveur : clavier virtuel | `192.168.56.102` |

### Prérequis

- Ubuntu ou une distribution Linux compatible.
- GCC pour compiler le programme C.
- Le paquet `build-essential`.
- Le module Linux `uinput`.
- Deux machines pouvant communiquer sur le réseau.
- Les permissions administrateur (`sudo`) pour accéder aux périphériques d'entrée.

Installation des outils nécessaires :

```bash
sudo apt update
sudo apt install build-essential
```

## 3. Partie 1 — Reconnaissance des périphériques

Cette partie consiste à identifier les différents périphériques détectés par le système Linux et à consulter leurs caractéristiques.

Plusieurs commandes système peuvent être utilisées :

| Commande | Informations obtenues |
|---|---|
| `lscpu` | Informations sur le processeur. |
| `free -h` | Mémoire RAM et espace swap. |
| `lsusb -t` | Arborescence des périphériques USB. |
| `lsusb -v` | Informations détaillées sur les périphériques USB. |
| `lspci -vnn` | Informations sur les périphériques PCI. |
| `lsblk` | Disques et partitions. |
| `ip -details link` | Interfaces réseau et leurs caractéristiques. |
| `cat /proc/asound/cards` | Cartes son détectées. |
| `cat /proc/bus/input/devices` | Périphériques d'entrée, notamment les claviers et souris. |
| `ls -l /dev/video*` | Fichiers de périphériques vidéo. |

### Consultation des périphériques d'entrée

Pour afficher les périphériques d'entrée reconnus par Linux :

```bash
cat /proc/bus/input/devices
```

Pour consulter les fichiers représentant les périphériques d'entrée :

```bash
ls -l /dev/input/
```

**Remarque :** le fichier source `inventaire.c`, mentionné dans le rapport, n'est pas inclus dans les fichiers actuellement disponibles. Les commandes ci-dessus permettent néanmoins d'effectuer une reconnaissance manuelle des périphériques.

## 4. Partie 2 — Partage du clavier avec kbshare

### 4.1. Principe de fonctionnement

Le programme `kbshare.c` permet de partager les événements d'un clavier entre deux machines Linux selon une architecture client-serveur.

- **Client (PC 1) :** détecte le clavier physique et lit ses événements grâce à l'interface Linux `evdev`, accessible à travers les fichiers `/dev/input/eventX`.
- **Serveur (PC 2) :** reçoit les événements par TCP et les reproduit à l'aide d'un clavier virtuel créé avec l'interface `uinput`.

Le programme transmet les événements d'appui, de relâchement et de répétition des touches.

Le port TCP utilisé par défaut est le port `5555`.

### 4.2. Compilation

Sur les deux machines, placer le fichier `kbshare.c` dans le dossier du projet.

Compiler le programme avec :

```bash
gcc -O2 -Wall -Wextra -o kbshare kbshare.c
```

Cette commande génère l'exécutable `kbshare`.

### 4.3. Configuration du serveur (PC 2)

Sur la machine serveur, charger le module permettant de créer un périphérique d'entrée virtuel :

```bash
sudo modprobe uinput
```

Vérifier éventuellement que le périphérique est disponible :

```bash
ls -l /dev/uinput
```

Démarrer ensuite le serveur :

```bash
sudo ./kbshare server -p 5555 -k monsecret
```

Le serveur :

1. Prépare un clavier virtuel.
2. Ouvre un port d'écoute TCP.
3. Attend une connexion du client.
4. Vérifie le secret partagé avant d'accepter les événements.
5. Reproduit les événements reçus sur le clavier virtuel.

### 4.4. Configuration du client (PC 1)

Sur la machine cliente, lancer :

```bash
sudo ./kbshare client -s 192.168.56.102 -p 5555 -k monsecret
```

Le client recherche automatiquement un clavier compatible si aucun périphérique n'est spécifié.

Il est également possible de consulter les périphériques détectés avec :

```bash
sudo ./kbshare list
```

Pour sélectionner manuellement un clavier :

```bash
sudo ./kbshare client -s 192.168.56.102 -p 5555 -k monsecret -d /dev/input/eventX
```

Remplacer `eventX` par le numéro correspondant au clavier identifié.

### 4.5. Activation et désactivation du partage

Après l'établissement de la connexion, le partage n'est pas activé immédiatement.

Le raccourci par défaut est :

**Ctrl gauche + Alt gauche + K**

Le fonctionnement est le suivant :

- **Mode OFF :** le clavier fonctionne normalement sur le PC 1.
- **Mode ON :** les événements du clavier sont capturés et transmis au PC 2.
- **Retour au mode OFF :** le même raccourci désactive le partage et rend le clavier au PC 1.

L'activation effective attend que toutes les touches soient relâchées afin d'éviter de laisser des touches bloquées.

Pour modifier la lettre du raccourci, l'option `-x` peut être utilisée. Exemple :

```bash
sudo ./kbshare client -s 192.168.56.102 -p 5555 -k monsecret -x J
```

L'option `-v` permet d'afficher les codes des touches détectées :

```bash
sudo ./kbshare client -s 192.168.56.102 -p 5555 -k monsecret -v
```

### 4.6. Authentification et sécurité

Le programme utilise un secret partagé entre le client et le serveur.

Le client transmet ce secret lors de la phase d'authentification. Le serveur le compare à la valeur attendue et refuse la connexion si le secret est incorrect.

Le secret peut être fourni avec l'option `-k` ou à travers la variable d'environnement `KBSHARE_SECRET`.

Exemple :

```bash
export KBSHARE_SECRET="monsecret"
sudo --preserve-env=KBSHARE_SECRET ./kbshare server
```

Sur le client, utiliser la même valeur.

**Limite de sécurité :** les données échangées par le programme ne sont pas chiffrées. Le secret partagé assure une vérification à la connexion, mais ne protège pas les communications contre leur interception. L'utilisation d'un réseau privé de confiance ou d'un tunnel SSH correctement configuré est donc recommandée.

## 5. Tests et vérifications

Pour vérifier le fonctionnement du projet, les tests suivants peuvent être effectués :

| Test | Résultat attendu |
|---|---|
| Compilation du programme | Création de l'exécutable `kbshare`. |
| Chargement du module `uinput` | Disponibilité de l'interface de clavier virtuel. |
| Démarrage du serveur | Le serveur attend une connexion sur le port 5555. |
| Connexion du client | Établissement de la connexion avec le serveur. |
| Secret incorrect | Connexion refusée par le serveur. |
| Activation du partage | Les événements clavier sont transmis au PC 2. |
| Désactivation du partage | Le clavier fonctionne de nouveau localement sur le PC 1. |
| Déconnexion du client | Libération des touches encore enfoncées sur le PC 2. |

Avant les tests, vérifier la communication entre les machines :

```bash
ping 192.168.56.102
```

## 6. Problèmes fréquents

### Permission refusée sur `/dev/input/eventX`

Le programme doit généralement être exécuté avec les privilèges administrateur :

```bash
sudo ./kbshare list
```

### Impossible d'ouvrir `/dev/uinput`

Vérifier que le module est chargé :

```bash
sudo modprobe uinput
```

### Connexion au serveur impossible

Vérifier :

- L'adresse IP du serveur.
- Le démarrage du serveur.
- Le port TCP utilisé.
- La connectivité réseau entre les deux machines.
- Les règles du pare-feu.

### Secret incorrect

Vérifier que le client et le serveur utilisent exactement le même secret.

### Le clavier ne fonctionne pas comme prévu

Vérifier le périphérique sélectionné, les permissions d'accès et la disposition du clavier utilisée (AZERTY ou QWERTY).

## 7. Limites et perspectives

Le programme constitue une démonstration du partage d'un clavier entre deux machines Linux.

Certaines améliorations peuvent être envisagées :

- Ajouter le chiffrement des communications.
- Améliorer la gestion des erreurs réseau.
- Tester différentes dispositions de clavier.
- Étendre les possibilités de reconnaissance des périphériques.
- Développer une interface graphique pour faciliter l'utilisation.

## 8. Conclusion

Ce projet permet de mettre en pratique la gestion des périphériques sous Linux, la programmation en C et la communication réseau.

La partie de partage du clavier repose sur les interfaces `evdev` et `uinput`, associées à une communication TCP entre un client et un serveur.

Il permet ainsi de comprendre comment Linux gère les événements des périphériques d'entrée et comment ceux-ci peuvent être transmis et reproduits sur une autre machine.

---

**Université des Sciences et de la Technologie Houari Boumediene (USTHB)**  
**Faculté d'Informatique — Département d'Informatique**  
**Module : Système d'exploitation**  
**Année universitaire : 2026–2027**
