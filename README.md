# Interface Charly pour MakerCraft

![Interface Charly pour MakerCraft : un ordinateur relié à une fraiseuse par la liaison série](img/interface-charly.png)

*[English below](#english)*

L'Interface Charly permet à [MakerCraft](https://makercraft.fe-be.fr) de piloter certaines machines Charly Robot par leur liaison série. Elle est gratuite, distribuée uniquement sous forme d'exécutable, et reste en **mode expérimental**.

**État au 20 décembre 2026 : aucune version n'est encore téléchargeable.** L'Interface est en train d'être séparée de MakerCraft. La première version arrivera dans les [Releases](../../releases) de ce dépôt, et l'installation depuis MakerCraft (Options > Machines) avec une version suivante de MakerCraft.

## Ce qu'elle fait

- envoyer à la machine un programme préparé dans MakerCraft ;
- suivre l'état et la position de la machine, mettre en pause, reprendre, arrêter ;
- tenir un journal des échanges, pour aider à diagnostiquer un problème ;
- fonctionner avec un émulateur, pour essayer sans machine.

Cartes visées : CNR1 et CNR2. Les autres commandes Charly ne sont pas prises en charge pour l'instant.

## Installation

Le plus simple : dans MakerCraft, ouvrir **Options > Machines** et cliquer sur **Installer** à la ligne « Interface Charly ». MakerCraft affiche la licence, télécharge l'interface depuis ce dépôt, vérifie l'archive et l'installe. « Charly Robot » apparaît ensuite dans la liste des machines.

Sans accès à Internet sur le poste : télécharger l'archive dans les [Releases](../../releases), vérifier son empreinte SHA-256, puis utiliser **Options > Machines > Installer depuis un fichier…**

## Sécurité

Faites toujours les premiers essais à vide, à basse vitesse, la main près de l'arrêt d'urgence. L'interface est fournie sans aucune garantie, voir la licence.

## Interopérabilité

L'Interface Charly est un programme indépendant, écrit pour permettre à MakerCraft de dialoguer avec des machines Charly Robot existantes, notamment celles des établissements scolaires. Elle ne contient aucun code provenant des logiciels livrés avec ces machines. Charly Robot, CharlyGraal et GPilote sont des marques ou des produits de leurs titulaires ; ce projet n'est ni affilié à eux, ni approuvé par eux.

## Pourquoi pas sous GPL

MakerCraft est libre et le restera. Le dialogue avec les Charly Robot n'étant documenté nulle part, il a dû être établi en partie par l'analyse du logiciel d'origine, dans le cadre que la loi prévoit pour l'interopérabilité (article L122-6-1 IV du Code de la propriété intellectuelle). Ces informations ne peuvent pas être diffusées à des tiers, alors que la GPL oblige à publier les sources : l'interface est donc distribuée gratuitement, en binaire seul, comme un programme séparé de MakerCraft. Explication complète : [POURQUOI-PAS-GPL.md](POURQUOI-PAS-GPL.md).

## Licence

Gratuiciel : utilisation et redistribution libres et gratuites du binaire, sans modification ni rétro-ingénierie. Texte complet : [LICENCE.md](LICENCE.md), traduction anglaise pour information : [LICENSE-en.md](LICENSE-en.md).

## Retours

Les retours d'essais sont les bienvenus dans les [Issues](../../issues) : précisez la machine, la carte et joignez le journal des échanges.

---

## English

The Charly Interface lets [MakerCraft](https://makercraft.fe-be.fr) drive some Charly Robot machines through their serial link. It is free of charge, distributed as an executable only, and still **experimental**.

**Status on 20 December 2026: no version can be downloaded yet.** The interface is being split out of MakerCraft. The first version will come in this repository's [Releases](../../releases), and installing it from MakerCraft (Options > Machines) with a later MakerCraft release.

### What it does

- send a program prepared in MakerCraft to the machine;
- follow the machine state and position, pause, resume, stop;
- keep a log of the exchanges to help diagnose problems;
- run against an emulator, to try it without a machine.

Targeted boards: CNR1 and CNR2. Other Charly controllers are not supported yet.

### Installation

The easiest way: in MakerCraft, open **Options > Machines** and click **Install** on the "Charly Interface" line. MakerCraft shows the licence, downloads the interface from this repository, checks the archive and installs it. "Charly Robot" then shows up in the machine list.

Without Internet access on the computer: download the archive from the [Releases](../../releases), check its SHA-256 hash, then use **Options > Machines > Install from file…**

### Safety

Always run the first tests without a workpiece, at low speed, with a hand near the emergency stop. The interface comes with no warranty, see the licence.

### Interoperability

The Charly Interface is an independent program, written so that MakerCraft can talk to existing Charly Robot machines, especially those found in schools. It contains no code from the software shipped with these machines. Charly Robot, CharlyGraal and GPilote are trademarks or products of their respective owners; this project is neither affiliated with nor endorsed by them.

### Why not under the GPL

MakerCraft is free software and will stay so. Since communication with Charly Robot machines is not documented anywhere, it had to be worked out partly by analysing the original software, within the limits French law sets for interoperability (article L122-6-1 IV of the Intellectual Property Code). This information may not be disclosed to third parties, whereas the GPL requires the source code to be published: so the interface is distributed free of charge, as a binary only, as a program separate from MakerCraft. Full explanation: [POURQUOI-PAS-GPL.md](POURQUOI-PAS-GPL.md) (French and English).

### Licence

Freeware: free use and redistribution of the unmodified binary, no modification or reverse engineering. Full text (French, legally binding): [LICENCE.md](LICENCE.md). English translation for information: [LICENSE-en.md](LICENSE-en.md).

### Feedback

Test reports are welcome in the [Issues](../../issues): tell us the machine and the board, and attach the exchange log.
