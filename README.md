# CogniNav Europe — Téléchargement APK Android (Bêta `0.4.0-beta`)

**CogniNav** est une application Android de navigation GPS européenne pensée pour le confort cognitif, la lisibilité immédiate et la sérénité des déplacements (départ sans hésitation, repères visuels, récupération calme en cas d'erreur, cartes hors-ligne Europe `B1`–`B10`, transports en commun et mode 100 % local — **sans compte, sans publicité, zéro API Google**).

> **Distribution binaire uniquement — Code source propriétaire fermé.**
> Ce dépôt héberge exclusivement les paquets APK officiels signés et leurs empreintes SHA-256. Le code source de CogniNav est propriétaire et fermé (voir `LICENSE`).
>
> **Version bêta expérimentale** : l'impact sur les utilisateurs humains n'a pas encore fait l'objet d'une étude clinique ou terrain formelle (`effet sur les utilisateurs non évalué`). Utilise toujours l'application dans le respect absolu du code de la route et de la signalisation réelle.

---

## Télécharger la dernière version (`v0.4.0-beta`)

Rends-toi dans la section **[Releases](https://github.com/Joss943/cogninav-releases/releases/tag/v0.4.0-beta)** :

| Variante | Usage recommandé | Taille | Empreinte `SHA-256` |
|---|---|---|---|
| **[CogniNav-Release-0.4.0-arm64.apk](https://github.com/Joss943/cogninav-releases/releases/download/v0.4.0-beta/CogniNav-Release-0.4.0-arm64.apk)** | **Smartphones Android modernes (`arm64-v8a`, Android 8.0+)** | `18,48 Mo` | `379DF0310F4D99FFAAF4BB7E90330906BB8DB456E0E03124638D4E88C9B59305` |
| **[CogniNav-Release-0.4.0-x86_64.apk](https://github.com/Joss943/cogninav-releases/releases/download/v0.4.0-beta/CogniNav-Release-0.4.0-x86_64.apk)** | Émulateurs et appareils Android `x86_64` | `19,28 Mo` | `18440C887074180BF8C2D53CC2231BD6140382010EC0DF827F21843BB9ED6CDC` |

Toutes les empreintes cryptographiques officielles sont publiées dans [`SHA256SUMS.txt`](SHA256SUMS.txt).

---

## Installation sur smartphone Android (`arm64-v8a`)

1. Télécharge **`CogniNav-Release-0.4.0-arm64.apk`** depuis la page [Releases](https://github.com/Joss943/cogninav-releases/releases/tag/v0.4.0-beta).
2. *(Recommandé)* Vérifie son empreinte `SHA-256` par rapport à `SHA256SUMS.txt`.
3. Ouvre le fichier APK sur ton téléphone Android (`Android 8.0` / API `26` ou plus récent) et autorise ponctuellement l'installation d'applications inconnues pour ton navigateur ou gestionnaire de fichiers.
4. Lance **CogniNav** : aucun compte n'est requis et aucune donnée personnelle ou médicale n'est demandée.

---

## Principales fonctionnalités de `0.4.0-beta`

- **Orientation immédiate au départ** : 3 états explicites (*Position incertaine*, *Direction confirmée*, *Sens inversé*), verrouillage de la rotation de carte à l'arrêt et disambiguïsation des sorties de gare.
- **Guidage apaisé et lisible** : police **Atkinson Hyperlegible**, contrastes élevés (thèmes *Aube*, *Nuit*, *Monochrome*), max 3 actions à l'écran (*Répète*, *Je suis perdu*, *Arrêter* sécurisé par double appui), compteur d'allure discret.
- **Bouton *« Je suis perdu »* calme** : diagnostic concret de la situation sans popup bloquante et réorientation progressive.
- **Cartes hors-ligne Europe (`B1`–`B10`) & packs corridors 1-tap** : 12 packs régionaux vérifiés SHA-256 et bouton *« Sauver ce trajet hors-ligne »* directement sur l'aperçu d'itinéraire.
- **Transports en commun européens** : horaires en direct et théoriques clairement distingués via MOTIS v2 (Transitous).
- **Confidentialité & Mode 100 % local** : zéro SDK Google, zéro traceur publicitaire, mode local strict sans requêtes réseau.

---

## Crédits & Licences tierces obligatoires

- **Données cartographiques** : © contributeurs [OpenStreetMap](https://www.openstreetmap.org/copyright) (licence **ODbL 1.0**).
- **Moteur de rendu cartographique** : MapLibre Native Android (licence **BSD-2-Clause**).
- **Protocoles de routage & transports** : Valhalla (**MIT**) et MOTIS v2 / Transitous (**MIT**).
- **Typographie** : Atkinson Hyperlegible (**SIL OFL 1.1**).
