# RQL - Android Auto sur le Virtual Cockpit (VW Polo AW)

Contenu de la carte SD : MIB STD2 Toolbox + RQL, pour les telephones **Android** (Android Auto).
Tu as un iPhone ? Prends plutot le depot CarPlay : **[Carplay-Polo-6](https://github.com/Hayumss/Carplay-Polo-6)**.

> **Important : je n'ai fait aucun test**, je n'ai pas de telephone Android. C'est le meme RQL que
> la version CarPlay (qui marche), donc ca devrait fonctionner. Si tu as une question ou un souci,
> passe sur le Discord.

> **RQL 1.6 = version de test.** Elle passe tous les tests sur PC mais n'a pas encore roule dans
> une voiture. Pour la version eprouvee, prends la **1.5** dans Releases. L'installation se fait en
> essai : si quelque chose ne va pas, redemarre l'autoradio et tout revient d'origine.

## Gratuit, pour toute la communaute

Ce projet est et restera **gratuit** : je ne veux pas le vendre, car je souhaite que toute la
communaute puisse en profiter.

Si le projet t'a aide et que tu veux le soutenir, tu peux faire un **don** (libre, sans obligation) :

**[Faire un don via PayPal](https://www.paypal.me/callmehayums)**

## Discord

**https://discord.gg/gAr964KJsX**

- Une question ? Le mieux est de passer par le Discord.
- Je realise aussi des **scripts personnalises et uniques (payants)** pour les Polo.
  Demande sur le Discord.

## Ce qu'il faut

- Polo AW avec le **Virtual Cockpit**
- Autoradio **MIB2 Standard avec navigation** (2 lecteurs SD), version **MST2_EU_VW_ZR_P0478T** ou **MST2_EU_VW_ZR_P0480T**
- Un **telephone Android** avec **Android Auto** (Google Maps ou Waze)
- **VCDS + cable + PC**, pour activer le Green Menu
- Une **carte SD** (FAT32, 32 Go maximum)

Pas sur de ta version ? Le bouton "1. Verifier la compatibilite" du menu RQL controle tout avant d'installer.

## Videos de l'installation

- [Etape 1](https://youtube.com/shorts/q8aKespAlyg)
- [Etape 2](https://youtu.be/oHZrEU40D3k)
- [Etape 3](https://youtu.be/bUIkfIEyZKI)
- [Etape 4](https://youtube.com/shorts/qKgQxyIqov4)

## Ce que ca devrait faire avec Android Auto

- La **carte Google Maps / Waze** du telephone sur le Virtual Cockpit
- Les **fleches de guidage** et la distance sur le cockpit
- Le **morceau en cours** sur la ligne media du cockpit
- Ce qui vient de la voiture et pas du telephone : **compte-tours** en haut, **infos moteur** a
  gauche (huiles, eau, couple, turbo, batterie), **resume du trajet** sur P, **mes records**,
  **zone rouge plus basse moteur froid**, **alerte boite chaude (DQ200)**, **turbo a refroidir**

Nouveau en 1.6 : **mode sport** (puissance, chronos 0-100 et 100-200, G, temperatures), **courbe de
puissance** a la fin d'un run et **profils en un clic** (Quotidien, Run, Minimal).

La pochette de la musique sur la carte et l'accueil anime sont pour l'instant reserves a CarPlay.
Tout se coche ou se decoche dans RQL_menu.

## Installation

1. Telecharger `RQL-Android-carte-SD` dans **Releases** (ou Code -> Download ZIP).
2. Copier tout le contenu a la RACINE d'une carte SD en **FAT32 et VIDE**
   (`metainfo2.txt` doit etre a la racine).
3. Carte dans le lecteur SD1 : MENU 10 s -> Testmode -> Software update -> MIBStd2_Online_Approval.
   L'autoradio redemarre.
4. Green Menu -> MIB STD2 Toolbox -> Customization -> GreenMenu -> Copy custom...
5. Fermer / rouvrir le Green Menu -> Customization -> RQL_menu :
   1. Verifier la compatibilite
   2. Installer en essai, puis redemarrer
   3. Branche le telephone, lance Android Auto et Google Maps ou Waze.
      Tout marche ? Attends 1 minute, puis "3. Mettre en definitif"

Installation refusee a cause de "dual navigation" ? Green Menu -> MIB STD2 Toolbox -> Customization
-> Navigation -> **Disable dual navigation**, redemarre l'autoradio, puis refais **2. Installer en essai**.

Un souci ? RQL_avance -> "Enregistrer un diagnostic ... sur la carte SD", puis envoie le fichier sur le Discord.

Detail dans `LISEZMOI.txt`.
