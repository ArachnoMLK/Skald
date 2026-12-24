# L'histoire de Skald

*[Read it in English](HISTORY.md)*

Chez les Vikings, le skald était le poète qui racontait les combats une fois la bataille finie. C'est ce que fait cette application avec tes replays Brawlhalla.

Voici comment on en est arrivé là, avec les réussites, les erreurs et tous ceux à qui on doit quelque chose.

## 1. Le point de départ : un replay n'est pas une vidéo

Un fichier replay ne contient aucune image. Il garde seulement les touches appuyées par chaque joueur, et à quel moment.

C'est une partition de musique, pas un enregistrement. Pour l'entendre, il faut un orchestre, et le seul orchestre était le jeu lui-même.

Fin octobre 2026, on a posé une question simple : et si on construisait le nôtre ? La première estimation disait « 6 à 18 mois de travail ». La recherche a commencé en public, dans [My biggest work](https://github.com/ArachnoMLK/My-biggest-work), avec des nouvelles régulières sur Discord.

## 2. Reconstruire le jeu règle par règle

Il fallait retrouver chaque règle : la gravité, les sauts, les esquives, les dashs, les coups, l'éjection, les armes qui tombent, les KO et les cartes.

Les premières étapes étaient modestes. Un personnage qui tombe et s'arrête au bon endroit, sur 122 cartes. Puis un personnage qui marche. Puis un qui saute.

Le problème : la moindre petite faute décale toute la suite. Un saut trop court de rien du tout, et dix secondes plus tard les deux joueurs ne sont plus au même endroit. Lors des premiers essais, un seul match sur 254 donnait le bon premier KO.

## 3. Le détour

Pour avancer, on a d'abord fait tourner le vrai jeu, installé sur le PC, derrière notre propre interface. Ça marchait, et ce lecteur est arrivé dans [WaveDash](https://github.com/ArachnoMLK/WaveDash), notre application d'origine.

Mais c'était lourd, il fallait une grosse copie du jeu, et le patch 11.02 a tout cassé : à chaque mise à jour, presque tous les noms à l'intérieur du jeu changent. On a refait la correspondance des 119 noms utiles, en grande partie grâce aux tables publiques de Bifrost.

## 4. Le déclic

Ce détour a donné l'outil qui manquait : un moyen de noter l'état exact du vrai jeu à chaque instant, puis de le comparer à notre simulateur.

Au lieu de deviner, on cherchait la première différence, on corrigeait la règle, et on recommençait. Le simulateur est passé d'un match juste sur 254 à **1 673 parties sur 1 675** qui finissent exactement comme dans le fichier.

On l'a ensuite réécrit en Rust. Un match se calcule maintenant en quelques millisecondes, et Brawlhalla ne démarre jamais.

## 5. Une application à part

Le lecteur vivait dans WaveDash, qui chargeait beaucoup de choses inutiles ici. On l'a sorti pour en faire une application consacrée à Brawlhalla. Son premier nom, « Brawlhalla Stats », était provisoire.

| Version | Ce qui est arrivé |
|---|---|
| 1.0.0 | Le lecteur, les stats, les légendes, les joueurs et les habitudes |
| 1.1.0 | Les esquives « in » et « out » après un coup |
| 1.2.x | Trois thèmes, les vues superposables, le radar, les caméras, la liste des échanges |
| 1.3.x | Les vraies dodge windows, le match en courbes, l'export en vidéo |
| 1.4.0 | Le nom Skald |

Les versions 1.2.x et la 1.3.0 ont servi aux tests et n'ont pas été proposées au téléchargement.

## 6. Nos erreurs, et comment on les a réglées

- **La récupération qui ne montait pas.** L'élan de certaines attaques est écrit comme une plage de valeurs, et on ignorait ces plages. Plus de mille attaques étaient concernées.
- **La vidéo en retard.** On croyait le simulateur faux, alors que notre vidéo de référence avait une demi-seconde de décalage. Un dash suivi d'un saut l'a prouvé.
- **L'arme ramassée par le mauvais joueur.** Elle arrivait trop tôt, parce qu'on avait oublié le temps de sa descente du ciel.
- **Les personnages qui disparaissaient.** Notre premier affichage vidait la mémoire de la carte graphique. Il a été refait en WebGL.
- **Les flammes de Yumiko et la vague de Loki.** Environ 2 400 dessins manquaient, puis certains effets ne suivaient pas leur trajectoire, à cause d'angles lus dans la mauvaise unité.
- **Les faux combos.** Une attaque en deux temps comptait pour deux coups. Le jeu donne un numéro commun à toutes les parties d'une attaque : on s'en sert désormais.
- **Les esquives oubliées.** Une partie en affichait 2 au lieu de 33. Toutes sont maintenant comptées.
- **Les parties manquantes.** Les vieux replays ne contiennent qu'un pseudo. Un ancien pseudo passait donc pour quelqu'un d'autre. L'application demande maintenant « c'est aussi toi ? ». Chez l'un de nous, on est passé de 5 515 à 10 230 parties.
- **La dodge window approximative.** Elle est maintenant recalculée à partir du jeu. Sur 72 combos testés image par image, 70 sont identiques et 2 diffèrent d'une seule image.
- **La mine de proximité transparente.** On dessinait seulement son voyant, sans sa coque en métal.

## 7. Ce qui n'est pas parfait

- Le lecteur demande un replay du patch 11.00 ou plus récent, et les fichiers de la même version du jeu.
- Certains replays du tout début de la 11.02 ne passent pas : les règles ont changé sans que le numéro de version change.
- Certains modes ne sont pas pris en charge, comme la horde.
- Tous les effets n'ont pas encore été comparés un par un avec le jeu.

Quand le résultat d'un match diffère de celui écrit dans le replay, l'application le dit.

## 8. Ce qui nous a inspirés

- **[BrawlTome](https://brawltome.app)** a montré qu'on pouvait regarder ses replays ailleurs que dans le jeu. Aucun code n'a été repris.
- **Yarralytics** a inspiré le radar : fond noir, silhouettes et trajectoires.
- **[Bifrost](https://github.com/Saorax/bifrost)** (Saorax, licence MIT) : ses tables de noms nous ont aidés à passer le patch 11.02.
- **[Dopamine](https://github.com/Dopamine-Apostols/Dopamine)** (licence MIT), étudié pendant nos recherches.
- **FezLaMala** : tests, retours et idées pour le thème Calme.
- **[unfortunatelyalex](https://github.com/unfortunatelyalex)** : contributions à la recherche publique.
- Les membres de la communauté Discord Valhøst, qui suivent le projet depuis le début.

## 9. Les outils utilisés

- **Application** : [Rust](https://www.rust-lang.org), [Tauri](https://tauri.app), [Preact](https://preactjs.com), [TypeScript](https://www.typescriptlang.org), [Vite](https://vite.dev), [electron-builder](https://www.electron.build) pour l'installateur
- **Sons du jeu** : [vgmstream](https://github.com/vgmstream/vgmstream)
- **Export vidéo** : [Mediabunny](https://github.com/Vanilagy/mediabunny)
- **Polices** : Londrina Solid et Schibsted Grotesk
- **Vidéo de présentation** : [Remotion](https://www.remotion.dev), [FFmpeg](https://ffmpeg.org), une musique créée pour l'occasion
- **Code** : écrit avec des assistants IA, surtout Claude (Anthropic) et un peu Codex (OpenAI), dirigés, testés et corrigés par ArachnoMLK

## 10. Nos règles

- Aucune image, aucun son et aucun fichier de Brawlhalla dans l'application : elle lit ceux de ton PC et ne modifie jamais le jeu.
- Rien ne touche au jeu en cours, au jeu en ligne ou à l'anti-triche.
- Tes replays restent chez toi. Depuis la 1.5.0, tu peux choisir de partager le résumé de tes parties en ligne ; rien ne part sans ton accord.

Projet non officiel, sans lien avec Blue Mammoth Games ou Ubisoft. Brawlhalla et ses personnages appartiennent à leurs propriétaires.
