# SchoolApp — Installation

**SchoolApp** est un logiciel de gestion scolaire : élèves et inscriptions, notes et bulletins
(primaire et secondaire), scolarité et finances, personnel et paie, emploi du temps et cahier de
texte, messagerie, espace parent…

Ce dépôt contient **le programme d'installation** et **les guides** pour qu'une école installe
SchoolApp elle-même, sans déplacement de l'éditeur.

> Site de présentation : <https://benitossavi.github.io/SchoolApp/>
>
> Éditeur : **SCHILOLOGISTIC TEC**
>
> Contact : **Benoît TOSSAVI** — **benitossavi@ymail.com** — appel et WhatsApp **+229 01 97 12 80 94**

---

## Quel mode d'installation choisir ?

| | **Mode 1 — PC de l'école + Tailscale Funnel** | **Mode 2 — Serveur loué chez un hébergeur** |
|---|---|---|
| Où tourne l'application | Sur un PC Windows de l'école | Sur un serveur (VPS Linux) loué |
| Adresse Internet | `https://<nom>.<réseau>.ts.net` (gratuite) | Votre propre nom de domaine, ex. `https://schoolapp.monecole.org` |
| Coût | Gratuit (hors électricité et Internet) | Location du serveur + nom de domaine (par an) |
| Disponibilité | Seulement quand le PC est allumé et connecté | 24 h/24 |
| Compétences | Savoir lancer un programme d'installation | Savoir copier-coller des commandes (guidé pas à pas) |
| Durée | 30 à 45 minutes | 45 à 60 minutes, + délai du nom de domaine |
| Guide | **[Guide 1](https://benitossavi.github.io/Schoolapp-installation/guide-1.html)** | **[Guide 2](https://benitossavi.github.io/Schoolapp-installation/guide-2.html)** |

**En résumé :** pour commencer simplement, choisissez le **mode 1**. Si l'application doit être
accessible à tout moment, ou si plusieurs écoles l'utilisent, choisissez le **mode 2**.

**Vous préférez ne pas installer vous-même ?** L'installation et la formation dans votre école
(avec la reprise de vos listes Excel) sont proposées pour **75 000 F CFA, une seule fois**.
Offre de lancement : **installation offerte aux 5 premières écoles**.

---

## Téléchargements

Les fichiers à télécharger sont dans la page
**[Téléchargements (dernière version)](https://github.com/benitossavi/SchoolApp-installation/releases/latest)** :

| Fichier | Pour |
|---|---|
| `Setup_SchoolApp_<version>.exe` | Mode 1 — PC Windows de l'école |
| `schoolapp-linux-x64.tar.gz` | Mode 2 — serveur Linux |
| `installer-schoolapp.sh` | Mode 2 — script d'installation du serveur (aussi dans ce dépôt, dossier [`linux/`](https://github.com/benitossavi/SchoolApp-installation/blob/main/linux/installer-schoolapp.sh)) |

L'installation est **neuve et vide** : elle ne contient que les réglages de base. Aucune donnée
d'une autre école n'est fournie.

---

## Après l'installation

1. **Envoyez l'adresse de votre application** à l'éditeur (benitossavi@ymail.com).
    Il crée à distance votre école et le compte de votre administrateur.
2. **Préparez vos listes Excel** (élèves, classes, personnel) : l'éditeur peut les reprendre
    pour vous éviter de tout ressaisir.
3. **30 jours d'essai gratuit**, sans engagement. L'abonnement se paie ensuite par
    **Mobile Money (MTN, Moov)**, depuis le menu **Paramètres > Abonnement**, et se prolonge tout seul.
    Sans abonnement, l'application reste consultable mais plus aucune saisie n'est possible.
4. **Mises à jour** : elles sont proposées dans l'application ; un administrateur les installe
    en un clic, quand il le décide.

---

## Abonnement

Même prix pour toutes les écoles, **sans limite d'élèves ni d'utilisateurs** (en F CFA) :

| Formule | Prix | Par mois |
|---|---|---|
| 1 mois | 10 000 | 10 000 |
| 2 mois | 19 000 | 9 500 |
| 3 mois (un trimestre) | 27 000 | 9 000 |
| 6 mois (deux trimestres) | 50 000 | 8 333 |
| 9 mois — l'année scolaire | 72 000 | 8 000 |
| 1 an — meilleur prix | 90 000 | 7 500 |

---

## Besoin d'aide ?

Écrivez à **benitossavi@ymail.com**, ou appelez / écrivez sur WhatsApp au **+229 01 97 12 80 94**,
en indiquant :

- le mode d'installation (1 ou 2) ;
- l'étape où vous êtes bloqué ;
- une **photo ou capture** du message d'erreur.

Ne communiquez jamais vos mots de passe (PostgreSQL, Tailscale, comptes de l'application) par
e-mail ou par WhatsApp.
