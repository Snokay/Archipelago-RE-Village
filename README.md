# RE Village Archipelago — beta 0.9.1.38

### 📖 [Setup guide / Guide d'installation](SETUP_GUIDE.md) · ⬇️ [Download / Télécharger](../../releases) · 💬 [Discord](https://discord.gg/yqKUMMkWhr)

*(Version française plus bas)*

[Archipelago](https://archipelago.gg) mod for **Resident Evil Village** (Steam, PC): the game's items
are shuffled with the other players of a multiworld.

> **Beta**: playable from start to finish, but expect bugs. Please report them (see below).

## Features

- **About 500 checks**: items placed in the world, the Duke's unique items and case upgrades, the
  Duke's dishes, hunting (meat), boss rewards, and optionally key items.
- Archipelago items in the world use the **AP logo** or the item's model, with their name
  ("[AP] …"); the Duke's shop shows what each purchase gives.
- **Key items** can be shuffled (vanilla, own zone, or zone and multiworld), always placed before the
  place where they are used. The Winged Key is progressive. The masks, Mounted Animal Skull, Dimitrescu's Key,
  Sanguis Virginis and Courtyard Key always stay in their original spot (softlock risk).
- **Unlimited Lockpick** (option, on by default): you start with a Lockpick that never runs out; the
  game's lockpick spots become regular checks.
- With hunting, the shuffled meats count for logic: the Duke's dishes are expected once you have
  received all of them. An animal that drops a double ration gives two hunting checks.
- **Duke's Dishes** (option `duke_dishes`, on by default): turn it off to remove the 6 dish checks if
  you don't like farming the hunt. Set `hunting` to 0 as well to have no meat checks either.
- **Boss Weapons** (option, on by default): logic expects weapons of different types and cases before
  the big bosses (Dimitrescu: 2 types + 1 case, Moreau: 3 + 2, Miranda: 4 + 3; the starting pistol counts).
- **Chris's segment has no checks**: Chris picks up his items normally.
- Recipes and unique treasures are marked as useful items, so other games do not overlook them.
- **Point of no return areas** (castle, dungeon…): excluded, sent automatically, or 100% mode (an
  invisible wall keeps you in while checks remain).
- **Traps** (optional): Bankruptcy, Screamer, Jammed Weapons, Damage, Empty Magazine.
- **DeathLink**, goals (game ending, the 4 Lords, or one Lord), required difficulty.
- **In-game menu** (**Insert** key): checks per area and room, "[AP]" markers above checks, hints,
  message log, help buttons, colours, connection.
- Two apworld versions: **French** and **English** (item and check names). YAML files work with both.

## Install

👉 **Step by step in the [setup guide](SETUP_GUIDE.md).** In short:

- **Launcher (recommended)**: unzip `RE_Village_Archipelago_0.9.1.38_launcher.zip`, run
  `RE_Village_AP_Launcher.exe`, **Setup** tab > pick the apworld language > **Install / update**
  (game closed). Then **Play** tab: room address, slot name, password. They are saved into the game:
  afterwards just start the game, it connects by itself.
- **Manual**: unzip `RE_Village_Archipelago_0.9.1.38_manuel.zip` and follow `LISEZMOI - README.txt`. To
  connect: **Insert** key in game > **RE Village Archipelago** window > **Connection** tab.

Requirements: Resident Evil Village on Steam (PC); [Archipelago 0.6](https://github.com/ArchipelagoMW/Archipelago/releases)
to generate or host. Start a **new game** on the difficulty required by your YAML. DLC is not supported.
**Xbox Game Pass / Microsoft Store**: not tested yet. Start the game from the Xbox app (the launcher's
"Play" button only saves the connection); if the Insert menu does not show up in game, REFramework
does not work on your version: please report it.

## PopTracker

A [PopTracker](https://github.com/black-sliver/PopTracker) pack is attached to each release
(`RE_Village_AP_poptracker_<version>.zip`): drop the zip into PopTracker's `packs` folder, open
**Resident Evil Village Archipelago** (French or English names), then click **AP** and enter the room
address and your slot. It shows the game's own map with every check, the key items, weapons, meats
and case upgrades you received (in colour once obtained), and what is in logic.

## Found a bug?

In-game menu, **Help** tab: give back received items, repair the case, send a stuck check near you.
Otherwise: launcher > **Bug report** (zips the logs on your Desktop) and send it with a description
(GitHub issue or [Discord](https://discord.gg/yqKUMMkWhr)).

## Credits

- Mod by **Snokayy**. 
- Built on [REFramework](https://github.com/praydog/REFramework) and [lua-apclientpp](https://github.com/black-sliver/lua-apclientpp). 
- Inspired by the [Resident Evil 7 Archipelago client from ElGrenier](https://github.com/ElGrenier/RE7_AP_SetupGuide) and the [Resident Evil 4 Archipelago launcher from Meta](https://github.com/LiterallyMetaphorical/RE4R-AP-Wizard). 
- **AI**: this project is developed with AI assistance; I review and verify the code. See [AI_DISCLOSURE.md](AI_DISCLOSURE.md).
- **Not affiliated with Archipelago**: this is an independent project. If you run into a problem, join the [Discord](https://discord.gg/yqKUMMkWhr) or open an [issue on GitHub](../../issues); please don't ask for help on the official Archipelago Discord.
- Resident Evil Village © Capcom; this project is not affiliated with Capcom.
---

# RE Village Archipelago — bêta 0.9.1.38 (français)

Mod [Archipelago](https://archipelago.gg) pour **Resident Evil Village** (Steam, PC) : les objets du jeu
sont mélangés avec ceux des autres joueurs d'un multiworld. Ce que tu ramasses peut appartenir à un
autre jeu, et tes objets peuvent tomber chez les autres.

> **Bêta** : le mod est jouable du début à la fin, mais attends-toi à des bugs. Signale-les (voir
> plus bas), c'est le but de cette version.

## Ce que contient le mod

- **Environ 500 checks** : objets posés dans le monde, articles uniques et valises du Duc, plats du
  Duc, chasse (viandes), récompenses de boss, et en option les objets clés.
- Les objets Archipelago au sol prennent le **logo AP** ou le modèle de l'objet, avec leur nom
  (« [AP] … »). Les achats chez le Duc affichent ce qu'ils donnent.
- **Objets clés** mélangés (au choix : à leur place, dans leur zone, ou zone et multiworld), toujours
  placés avant l'endroit où ils servent. La Clé ailée est progressive. Les masques, le Trophée de chasse,
  la Clé de Dimitrescu, le Sanguis Virginis et la Clé de la cour restent toujours à leur place (risque de blocage).
- **Crochet illimité** (option, activée par défaut) : tu commences avec un Crochet qui ne s'use
  jamais ; les emplacements des crochets du jeu deviennent des checks comme les autres.
- Avec la chasse, les viandes mélangées comptent pour la logique : les plats du Duc sont attendus
  quand tu les as toutes reçues. Un animal qui lâche une double ration donne deux checks de chasse.
- **Plats du Duc** (option `duke_dishes`, activée par défaut) : désactive-la pour retirer les 6 checks de
  plats si tu n'aimes pas farmer la chasse. Mets aussi `hunting` à 0 pour n'avoir aucun check de viande.
- **Armes pour les boss** (option, activée par défaut) : la logique attend des armes de types différents
  et des valises avant les gros boss (Dimitrescu : 2 types + 1 valise, Moreau : 3 + 2, Miranda : 4 + 3 ;
  le pistolet de départ compte).
- **Passage de Chris sans checks** : Chris ramasse ses objets normalement.
- Les formules et les trésors uniques sont classés « utiles », pour que les autres jeux ne les négligent pas.
- **Zones sans retour** (château, cachots…) : checks exclus, envoyés automatiquement, ou mode 100 %
  (un mur invisible t'empêche de partir tant qu'il reste des checks).
- **Pièges** (en option) : Faillite, Screamer, Armes bloquées, Dégâts, Chargeur vidé.
- **DeathLink**, objectifs (fin du jeu, les 4 Seigneurs, ou un Seigneur seul), difficulté imposée.
- **Menu en jeu** (touche **Inser**) : liste des checks par zone et par salle, marqueurs « [AP] »
  au-dessus des checks, hints, journal des messages, aide en cas de bug, couleurs, connexion.
- Deux versions de l'apworld : **français** et **anglais** (noms des objets et des checks). Les YAML
  marchent avec les deux.

## Installation

👉 **Tout est expliqué pas à pas dans le [guide d'installation](SETUP_GUIDE.md#guide-dinstallation--re-village-archipelago).** En bref :

### Avec le launcher (conseillé)

1. Décompresse `RE_Village_Archipelago_0.9.1.38_launcher.zip` où tu veux.
2. Lance `RE_Village_AP_Launcher.exe`, onglet **Installation** : il trouve le jeu et Archipelago tout
   seul. Choisis la langue de l'apworld puis **Installer / mettre à jour** (jeu fermé). REFramework est
   installé s'il manque.
3. Onglet **Jouer** : entre l'adresse de la room, ton nom de slot et le mot de passe. C'est enregistré
   dans le jeu : ensuite, lancer le jeu suffit, il se connecte tout seul.

Le launcher sert aussi à préparer ton YAML (**Mes options**) et à héberger une partie (**Héberger**).

### À la main

Décompresse `RE_Village_Archipelago_0.9.1.38_manuel.zip` et suis `LISEZMOI - README.txt`. Pour te
connecter : touche **Inser** en jeu > fenêtre **RE Village Archipelago** > onglet **Connexion**.

## Jouer

- **Pré-requis** : Resident Evil Village sur Steam (PC), [Archipelago 0.6](https://github.com/ArchipelagoMW/Archipelago/releases)
  pour générer ou héberger.
- Commence une **nouvelle partie** dans la difficulté demandée par ton YAML (le mod prévient si ce
  n'est pas la bonne : aucun check ne compte dans une autre difficulté).
- Le DLC (Shadows of Rose, Mercenaires) n'est pas pris en charge.
- **Xbox Game Pass / Microsoft Store** : pas encore testé. Lance le jeu depuis l'application Xbox
  (le bouton « Jouer » du launcher ne fait que noter la connexion) ; si le menu Inser n'apparaît pas
  en jeu, REFramework ne marche pas sur ta version : signale-le.

## PopTracker

Un pack [PopTracker](https://github.com/black-sliver/PopTracker) est joint à chaque version
(`RE_Village_AP_poptracker_<version>.zip`) : pose le zip dans le dossier `packs` de PopTracker,
ouvre **Resident Evil Village Archipelago** (noms en français ou en anglais), puis clique **AP** et
entre l'adresse de la room et ton slot. Il montre la vraie carte du jeu avec tous les checks, les
objets clés, armes, viandes et valises reçus (en couleur une fois obtenus), et ce qui est dans la logique.

## Un bug ?

1. Dans le menu en jeu, onglet **Aide** : redonner les objets reçus, réparer la mallette, valider un
   check bloqué tout près de toi.
2. Sinon : launcher > **Rapport de bug** (crée un zip des journaux sur ton Bureau) et envoie-le avec
   une description de ce qui s'est passé (issue GitHub ou [Discord](https://discord.gg/yqKUMMkWhr)).

## Crédits

- Mod par **Snokayy**.
- Basé sur [REFramework](https://github.com/praydog/REFramework) et [lua-apclientpp](https://github.com/black-sliver/lua-apclientpp).
- Inspiré du client Archipelago de Resident Evil 7 et du launcher Archipelago de Resident Evil 4.
- **IA** : ce projet est développé avec l'aide d'une IA ; je relis et vérifie le code. Voir [AI_DISCLOSURE.md](AI_DISCLOSURE.md).
- **Non affilié à Archipelago** : c'est un projet indépendant. En cas de problème, rejoins le [Discord](https://discord.gg/yqKUMMkWhr) ou ouvre un [rapport sur GitHub](../../issues) ; ne demande pas d'aide sur le Discord officiel d'Archipelago.
- Resident Evil Village © Capcom ; ce projet n'est pas affilié à Capcom.
