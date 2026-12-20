# Pourquoi l'Interface Charly n'est pas sous GPL

Texte du 20 décembre 2026, repris dans le README de ce dépôt, sur la page de licence du site et dans l'archive de l'Interface Charly.

## Texte français

MakerCraft est un logiciel libre, sous licence GNU GPL version 3 ou ultérieure, et il le restera. L'Interface Charly, elle, est distribuée gratuitement mais sans ses sources. Ce n'est pas un changement de cap : c'est une contrainte juridique qui ne concerne que cette interface.

**Le dialogue avec les Charly Robot n'est documenté nulle part.** Mécanumeric n'a jamais publié la façon dont ses cartes de commande échangent avec l'ordinateur. Pour que MakerCraft puisse piloter les machines encore présentes dans de nombreux établissements, ce dialogue a dû être établi en partie par l'analyse du logiciel livré avec ces machines.

**La loi encadre strictement ce type d'analyse.** L'article L122-6-1 IV du Code de la propriété intellectuelle autorise à analyser un logiciel quand c'est indispensable pour obtenir l'interopérabilité avec un programme créé de façon indépendante. En contrepartie, les informations obtenues ne peuvent servir qu'à cette interopérabilité et ne peuvent pas être communiquées à des tiers, sauf si c'est nécessaire à cette fin.

**Or la GPL oblige à publier les sources.** Toute personne qui reçoit un programme sous GPL a le droit d'en obtenir le code source complet. Publier les sources de l'interface reviendrait à diffuser à tout le monde le détail du dialogue avec les machines, ce que la loi ne permet pas. L'interface ne peut donc pas être sous GPL : elle est distribuée en binaire seul, sous une licence de gratuiciel qui interdit sa modification et sa rétro-ingénierie.

**Pourquoi un programme séparé.** MakerCraft contient du code repris d'autres logiciels libres sous GPL (LaserGRBL, Candle, UGS). Leurs auteurs n'ont accordé aucune exception pour du code fermé, et l'interface ne peut pas être fusionnée avec MakerCraft. L'Interface Charly est donc un exécutable à part : MakerCraft le lance et échange des messages avec lui, selon une interface publique et documentée. Elle ne contient aucune ligne de MakerCraft, et MakerCraft ne contient aucune ligne de l'interface. Une permission ajoutée à la licence de MakerCraft (fichier `LICENSE-EXCEPTION.md`) confirme que cette association est autorisée pour la partie dont l'auteur détient les droits.

**Ce que cela change pour vous.** Rien sur MakerCraft, qui reste libre, complet et utilisable sans l'interface. L'interface est gratuite, vous pouvez l'installer et la redistribuer librement, dans un établissement comme chez vous. Si vous n'avez pas de Charly Robot, vous n'en avez pas besoin.

Le format des fichiers de configuration des Charly Robot et la sortie ISO pour GPilote, qui ne posent pas ce problème, restent publiés dans le dépôt libre de MakerCraft.

## English text

MakerCraft is free software under the GNU GPL version 3 or later, and will stay so. The Charly Interface is distributed free of charge but without its source code. This is not a change of direction: it is a legal constraint that only affects this interface.

**Communication with Charly Robot machines is not documented anywhere.** Mécanumeric never published how its controller boards talk to the computer. To let MakerCraft drive the machines still found in many schools, this communication had to be worked out partly by analysing the software shipped with these machines.

**French law strictly frames this kind of analysis.** Article L122-6-1 IV of the French Intellectual Property Code allows a program to be analysed when this is essential to achieve interoperability with an independently created program. In return, the information obtained may only be used for that interoperability and may not be given to third parties, unless this is necessary for that purpose.

**The GPL requires the source code to be published.** Anyone who receives a GPL program is entitled to its complete source code. Publishing the source of the interface would mean disclosing the details of the machine communication to everyone, which the law does not allow. So the interface cannot be under the GPL: it is distributed as a binary only, under a freeware licence that forbids modification and reverse engineering.

**Why a separate program.** MakerCraft contains code taken from other GPL free software (LaserGRBL, Candle, UGS). Their authors have not granted any exception for closed code, so the interface cannot be merged into MakerCraft. The Charly Interface is a separate executable: MakerCraft launches it and exchanges messages with it through a public, documented interface. It contains no line of MakerCraft, and MakerCraft contains no line of the interface. An additional permission in the MakerCraft licence (`LICENSE-EXCEPTION.md`) confirms that this combination is allowed for the part whose copyright the author holds.

**What it means for you.** Nothing changes for MakerCraft, which stays free, complete and usable without the interface. The interface is free of charge, and you may install and redistribute it freely, at school or at home. If you do not own a Charly Robot, you do not need it.

The format of the Charly Robot configuration files and the ISO output for GPilote, which do not raise this issue, remain published in the free MakerCraft repository.
