# NoAn — No Operator Attached Network

> **Un réseau sans opérateur. Vos données, vos ondes.**

🇬🇧 [English version](Readme.md)

---

## L'idée

**NoAn permet à n'importe qui de déployer rapidement, où qu'il soit, son propre réseau radio pour transmettre de petites quantités de données, simplement et pour un coût minimal.**

Pas d'opérateur télécom, pas d'abonnement, pas de carte SIM, pas de dépendance à un cloud : quelques cartes électroniques à une vingtaine d'euros, une antenne, un vieil ordinateur ou un Raspberry Pi, et votre réseau fonctionne, en ville comme en pleine campagne, là où il n'y a pas de couverture mobile.

NoAn est pensé pour des données **petites mais utiles** : une température, une alerte, un niveau, une position, un état, un court message.

---

## Pour quoi faire ?

NoAn est idéal pour :

- **l'IoT** — capteurs connectés, objets autonomes, domotique étendue ;
- **la télésurveillance** — alertes d'intrusion, ouverture de porte ou de portail, détection de présence, surveillance de sites isolés ;
- **le monitoring passif** — relevés réguliers sans intervention : météo, niveau d'eau d'une cuve ou d'une rivière, humidité d'un sol, température d'une serre ou d'une chambre froide, état d'une batterie ou d'un panneau solaire ;
- **les zones sans réseau** — exploitations agricoles, chantiers, refuges, terrains isolés, zones sinistrées ;
- **l'expérimentation et l'apprentissage** — comprendre et construire un vrai réseau, de la radio jusqu'au serveur.

NoAn n'est **pas** fait pour la vidéo, la voix ou les gros fichiers : c'est un réseau de petites données.

---

## Les principes

- **Simple** — du matériel courant (ESP32, Arduino), l'Arduino IDE, un serveur sur n'importe quel PC.
- **Longue portée** — plusieurs kilomètres entre un END DEVICE et une BASE STATION, grâce à LoRa.
- **Rapide à déployer** — les BASE STATIONS sont « bêtes » et interchangeables : on les ajoute, on les déplace, sans rien reconfigurer.
- **Autonome** — fonctionne sans Internet ; la connexion à Internet est une option.
- **Maîtrisé** — toutes les données passent par **votre** DATA CENTER et restent chez vous.
- **Ouvert** — protocole, code et choix matériels documentés et libres.

---

## Architecture

Un réseau NoAn repose sur trois briques : les **END DEVICES**, les **BASE STATIONS** et le **DATA CENTER**.

```
          ┌───────────────────────────────────────────────┐
          │              DATA CENTER — remote             │   (optionnel)
          │            Internet · multi-réseaux           │
          │                tableau de bord                │
          └───────────────────────┬───────────────────────┘
                                  │ Internet
          ┌───────────────────────┴───────────────────────┐
          │              DATA CENTER — local              │
          │               PC / Raspberry Pi               │
          │           routage · auth · stockage           │
          └──────┬────────────────┬────────────────┬──────┘
             USB/série        Wi-Fi/IP            GSM
                 │                │                │
          ┌──────┴──────┐  ┌──────┴──────┐  ┌──────┴──────┐
          │     BASE    │  │     BASE    │  │     BASE    │
          │  STATION 0  │  │  STATION 1  │  │  STATION 2  │
          │   (câblée)  │  │             │  │             │
          └──────┬──────┘  └──────┬──────┘  └──────┬──────┘
       ~ ~ ~ ~ ~ ~ ~ ~ ~ Radio LoRa 868 MHz ~ ~ ~ ~ ~ ~ ~ ~ ~
             │      │           │           │           │
           ┌─┴──┐ ┌─┴──┐      ┌─┴──┐      ┌─┴──┐      ┌─┴──┐
           │ A  │ │ B  │      │ C  │      │ D  │      │ E  │   END DEVICES
           └────┘ └────┘      └────┘      └────┘      └────┘
```

### Les rôles

| Brique | Ce qu'elle fait | Matériel type | Dossier |
|---|---|---|---|
| **END DEVICE** | L'équipement final, sur le terrain : lit des capteurs ou commande un actionneur, envoie et reçoit de petits messages radio. Peut dormir pour économiser sa batterie. | Heltec WiFi LoRa 32, Arduino + shield LoRa, cartes nRF52840 | `end_device/` |
| **BASE STATION** | L'antenne du réseau : écoute la radio et transmet chaque message reçu au DATA CENTER, avec la qualité du signal (RSSI, SNR). Relaie aussi les messages du DATA CENTER vers les END DEVICES. Ne prend aucune décision. | Heltec WiFi LoRa 32 | `base_station/` |
| **BASE STATION câblée** | Une BASE STATION branchée directement sur le DATA CENTER local en USB/série, sans Wi-Fi. Idéale pour démarrer. | Heltec WiFi LoRa 32, Arduino + shield Dragino | `base_station/` |
| **BASE STATION GSM** | Une BASE STATION isolée, hors de portée du Wi-Fi, qui rejoint le DATA CENTER par le réseau mobile. Permet de couvrir un site distant (champ, refuge, chantier) avec une seule carte SIM, quel que soit le nombre d'END DEVICES autour. | Heltec WiFi LoRa 32 + modem cellulaire 4G / LTE-M | `base_station/` |
| **DATA CENTER — local** | Le cerveau du réseau, sur place : authentifie les END DEVICES, élimine les doublons, enregistre les données, route les messages, met en attente les envois. Fonctionne sans Internet. | PC, Raspberry Pi, mini-PC | `datacenter/local/` |
| **DATA CENTER — remote** | Optionnel, accessible par Internet : centralise un ou plusieurs réseaux NoAn, sauvegarde les données, propose un accès à distance. | Serveur en ligne, VPS | `datacenter/remote/` |

### Comment ça marche

- **Premier arrivé, premier servi** — un END DEVICE n'est rattaché à aucune BASE STATION en particulier. Il émet, et toutes les BASE STATIONS à portée transmettent son message. Le DATA CENTER garde le premier exemplaire, supprime les doublons et retient la BASE STATION qui capte le mieux cet END DEVICE pour lui répondre plus tard.
- **Tout passe par le DATA CENTER** — même les messages d'un END DEVICE à un autre. Les END DEVICES et les BASE STATIONS restent simples ; toute l'intelligence est au même endroit, facile à faire évoluer.
- **Des BASE STATIONS sans état** — on peut ajouter, déplacer ou retirer une BASE STATION à tout moment, sans rien reconfigurer.
- **Local d'abord, remote ensuite** — le réseau fonctionne entièrement avec le DATA CENTER local ; le DATA CENTER remote ne fait qu'étendre l'accès et la sauvegarde via Internet.
- **Trois liens possibles entre BASE STATION et DATA CENTER** — USB/série (BASE STATION câblée), Wi-Fi/IP, ou GSM pour les sites isolés. Le choix du lien ne change rien pour les END DEVICES : ils parlent toujours la même radio et le même protocole.
- **Le GSM reste une option** — les END DEVICES ne dépendent jamais d'un opérateur. Seule une BASE STATION isolée peut, si besoin, emprunter le réseau mobile pour rejoindre le DATA CENTER : une seule carte SIM pour toute une zone, au lieu d'une par capteur.

---

## Les types de messages

| Type | Sens | Exemple |
|---|---|---|
| **E2M** — *End to Master* | END DEVICE → DATA CENTER | un capteur envoie une mesure |
| **E2E** — *End to End* | END DEVICE → DATA CENTER → END DEVICE | l'END DEVICE A envoie un message à l'END DEVICE B |
| **M2E** — *Master to End* | DATA CENTER → END DEVICE | le DATA CENTER envoie une commande à un actionneur |
| **ACK** | dans les deux sens | accusé de réception |

**END DEVICES sur batterie :** ils dorment la plupart du temps et ne peuvent pas écouter en permanence. Après chaque émission, un END DEVICE ouvre une courte **fenêtre d'écoute** ; le DATA CENTER en profite pour lui livrer les messages en attente. Un END DEVICE branché sur secteur, lui, peut écouter en continu.

---

## Format des paquets (ébauche)

Tous les paquets partagent un en-tête binaire compact de 7 octets :

```
┌──────────┬───────────┬─────────────┬───────────┬─────────────────────┐
│ ver|type │  source   │ destination │  numéro   │   données utiles    │
│ 1 octet  │ 2 octets  │  2 octets   │ 2 octets  │ jusqu'à ~200 octets │
└──────────┴───────────┴─────────────┴───────────┴─────────────────────┘
```

> ⚠️ Le protocole est une ébauche et évoluera jusqu'à la version 1.0.

---

## Performances attendues

| | Valeur typique |
|---|---|
| Portée en ville | 1 à 3 km |
| Portée à la campagne | 5 à 15 km |
| Portée en vue directe (BASE STATION sur un point haut) | 20 à 50 km et plus |
| Débit | de 0,3 à ~20 kbit/s selon les réglages |

---

## Radio et réglementation

NoAn utilise des bandes libres de licence.
À terme, la couche radio sera séparée du protocole : NoAn pourra fonctionner sur LoRa, mais aussi sur d'autres modulations (GFSK, etc.).

---

## Sécurité

*À compléter.*

---

## Organisation du dépôt

```
NoAn-NoOperatorAttachedNetwork/
├── end_device/          # programmes des END DEVICES
│   ├── tx/              # émission
│   ├── rx/              # réception
│   └── encryption/      # chiffrement
├── base_station/        # programmes des BASE STATIONS
│   ├── tx/
│   ├── rx/
│   └── encryption/
├── datacenter/
│   ├── local/           # DATA CENTER local (routage, authentification, stockage)
│   └── remote/          # DATA CENTER distant (optionnel, via Internet)
├── LICENSE
├── Readme.md            # version anglaise
└── Readme.fr.md         # version française
```

---

## Contribuer

NoAn est un projet fait maison, et toutes les contributions sont bienvenues :

- testez-le sur de nouvelles cartes et partagez vos résultats de portée ;
- améliorez les programmes ou le DATA CENTER ;
- rédigez des guides et de la documentation ;
- ouvrez des *issues* pour proposer des idées ou poser des questions.

Avant un changement important, ouvrez d'abord une *issue* pour en discuter.

---

## Licence

MIT — voir [`LICENSE`](LICENSE).

---

**NoAn — No Operator Attached Network.**
*Petites données, longue portée, aucun opérateur.*
