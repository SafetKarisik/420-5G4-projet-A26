---
title: "Notes de cours"
---

## 1. Introduction au live coding musical

### 1.1. Qu'est-ce que le live coding musical ?

Le live coding consiste à écrire ou à modifier un programme directement pendant son exécution. Le live coding peut notamment être utilisé dans les arts visuels, les performances audiovisuelles, l'art génératif, la danse, le théâtre, l'éducation et la robotique expérimentale.

Dans le cadre de notre cours, nous allons plutôt nous concentrer sur la partie musicale avec Strudel, tout en incluant une partie visuelle grâce à son intégration de Hydra.

Dans un environnement comme Strudel, chaque pattern peut représenter une séquence musicale qui se répète sur un intervalle de temps appelé cycle. On peut alors définir le tempo de notre composition en cycles par seconde, ou CPS pour faire plus court.

La personne derrière le code peut alors modifier les rythmes, les mélodies et les effets sonores en temps réel. Cette pratique permet donc une forme d'improvisation musicale grâce aux algorithmes.

Dans le mouvement Algorave, dont le nom provient de la combinaison des mots « algorithme » et « rave », le code est souvent projeté derrière l'artiste, permettant au public non seulement de profiter de la musique créée dans le programme, mais aussi de comprendre le processus créatif derrière celle-ci.

**Exemple de performance en direct :**

- [DJ_Dave Live Set | @beatport Live | Los Angeles](https://youtu.be/t9EWqVuI1nc?si=2JlpJ3A88VsSecsw)

### 1.2. Origine et évolution du live coding

**Années 1970**

La propagation du langage Forth dans les années 1970 a été un événement significatif dans le développement de la programmation interactive pour les applications en temps réel. Son architecture permettait aux opérations d'être redéfinies de manière interactive pendant l'exécution du programme. Son noyau était également particulièrement rapide et léger pour l'époque.

En 1979, Doug Collinge crée le langage Moxie, initialement développé sous la forme d'un package pour Forth. Ce langage permettait de programmer des opérations dont l'exécution était organisée dans le temps. Il a ensuite été réimplémenté en langage C par Roger Dannenberg sous le nom de Moxc. Ce dernier combinait la programmation procédurale avec des descriptions déclaratives semblables à des partitions musicales, permettant ainsi de définir des comportements interactifs en temps réel.

**Années 1990-2000**

En 1996, James McCartney crée SuperCollider, un environnement de programmation destiné à la synthèse sonore et à la création musicale. Dans son architecture client-serveur actuelle, le langage orienté objet `sclang` communique avec un moteur audio nommé `scsynth` à l'aide du protocole OSC (*Open Sound Control*). SuperCollider permet à l'utilisateur de créer ses propres synthétiseurs et de programmer des séquences musicales à l'aide de patterns. Tout comme Forth, SuperCollider permet également de modifier certaines parties du code pendant l'exécution du programme, ce qui favorise l'expérimentation et l'improvisation musicale.

Avant les années 2000, plusieurs versions de SuperCollider étaient déjà en circulation et certaines écoles utilisaient même ces versions. Un événement qui a toutefois eu un impact important sur le développement du live coding est l'atelier présenté par McCartney en 2000 lors de l'International Computer Music Conference (ICMC), où il a démontré comment programmer des synthétiseurs de manière fluide à l'aide d'un langage de programmation textuel. Bien qu'il s'agisse d'une démonstration logicielle et non d'une performance musicale, plusieurs participants ont réalisé qu'il était possible d'utiliser le code comme un instrument musical plutôt que comme un simple moyen de créer des instruments.

C'est également au sein de la communauté SuperCollider que les expressions « live programming » et « code live » commencent à être utilisées entre 2000 et 2001. En 2001, Fabrice Mogini réalise une performance de live coding dans une boîte de nuit à Londres, durant laquelle il programme des patterns musicaux avec SuperCollider tout en projetant son code sur un mur.

**2004 — TOPLAP**

En 2004, c'est la naissance de TOPLAP, une organisation dont le but est de rassembler une communauté autour du live coding. C'est lors du symposium *Changing Grammars*, organisé par Renate Wieser et Julian Rohrhuber, que l'organisation est créée. TOPLAP est un acronyme qui signifie *Temporary Organisation for the Promotion of Live Algorithm Programming*. La communauté poursuit ses échanges à travers un wiki ainsi qu'une liste de diffusion par courriel. Un manifeste est rédigé en 2004 afin d'établir les principes et la philosophie de la communauté.

L'un des principes fondamentaux du manifeste de TOPLAP est de rendre le processus de création visible au public. Les artistes sont donc encouragés à projeter leur code durant leurs performances afin que le public puisse observer les modifications apportées au programme en temps réel. La philosophie de TOPLAP repose également sur l'idée que le code peut être utilisé comme un instrument artistique à part entière. Selon le manifeste, il n'est pas nécessaire de comprendre le code pour apprécier une performance de live coding, tout comme il n'est pas nécessaire de savoir jouer de la guitare pour apprécier la performance d'un guitariste.

**Pour en apprendre davantage :**
- [Manifeste officiel de TOPLAP (2004)](https://toplap.org/wiki/Read_me_paper.html)

**2006-2015 — TidalCycles**

Vers 2006, Alex McLean commence le développement de Tidal alors qu'il est étudiant à Goldsmiths, à Londres. Le projet débute avec la création d'un langage de programmation spécialisé permettant d'explorer et de manipuler des patterns rythmiques. Au départ, son objectif était principalement d'analyser les structures rythmiques, notamment dans la poésie sonore. Cependant, McLean décide rapidement d'utiliser cette technologie pour créer de nouvelles structures musicales plutôt que de simplement les analyser.

Entre 2007 et 2011, Tidal devient un élément important des recherches d'Alex McLean sur la programmation fonctionnelle et la création musicale. Dès le début, le code du projet est partagé sous une licence libre et open source, permettant à d'autres développeurs et artistes de contribuer à son évolution. En 2009, McLean présente publiquement Tidal lors d'une conférence consacrée au live coding musical avec Haskell.

En 2013, lors d'une résidence artistique à Barcelone, Alex McLean commence à documenter davantage TidalCycles et organise son premier véritable atelier consacré à cette technologie. Le projet commence ensuite à attirer davantage de membres de la communauté, notamment Mike Hodnick avec son projet *365 Tidal Patterns*. En 2015, Julian Rohrhuber commence également le développement de SuperDirt, un moteur sonore basé sur SuperCollider, afin d'améliorer les possibilités de traitement audio utilisées avec TidalCycles. 

- [Tidal History par Alex McLean](https://tidalcycles.org/docs/around_tidal/tidal_history)

**2011-2012 - Algorave**
Vers 2011, Alex McLean et Nick Collins introduisent le terme Algorave, une combinaison des mots *Algorithm* et *Rave* comme nous l'avons abordé précedemment. Ce mouvement vise à rassembler des artistes qui utilisent des algorithmes pour créer de la musique électronique dansante. Les premiers événements Algorave commencent à être organisés en 2012, permettant ainsi au live coding de rejoindre un public plus large en dehors du milieu universitaire.

Les événements Algorave reprennent notamment la philosophie de TOPLAP en encourageant les artistes à projeter leur code durant leurs performances. Au fil des années, le mouvement se développe à l'échelle internationale et contribue à la popularisation du live coding musical. Ces événements permettent également aux artistes de partager leurs connaissances, d'expérimenter avec différentes technologies et de développer de nouvelles formes de performances audiovisuelles.

- [Site officiel d'algorave](https://algorave.com)

**2012-Sonic Pi**
En 2012, Sam Aaron, chercheur à l'Université de Cambridge, commence le développement de Sonic Pi. L'objectif initial du projet est de faciliter l'apprentissage de la programmation auprès des jeunes en utilisant la création musicale. Sonic Pi est un environnement de programmation libre et gratuit qui utilise un langage basé sur Ruby, permettant de créer et de modifier des compositions musicales en temps réel.

Bien que Sonic Pi soit initialement développé dans un contexte éducatif, il devient également un outil de création musicale utilisé par des artistes lors de performances de live coding. Son accessibilité et sa simplicité permettent à des personnes ne possédant pas nécessairement de connaissances approfondies en informatique ou en théorie musicale de découvrir cette pratique.

- [Site officiel de Sonic Pi](https://sonic-pi.net/index.html)
- [Raspberry Pi Foundation — Sonic Pi: a free music and computing resource](https://www.raspberrypi.org/blog/sonic-pi-free-music-and-computing-resource)

**2022 - Strudel**

Strudel est une version de TidalCycles réécrite en JavaScript par Alex McLean et Felix Roos en 2022. Strudel devient rapidement un projet collaboratif, gratuit et open source. Comme mentionné précédemment, TidalCycles est un langage permettant de créer et de manipuler des patterns algorithmiques. Bien qu'il soit principalement utilisé pour la musique, il peut être utilisé pour n'importe quel genre de pattern, même le crochet.

Tidal était initialement implémenté sous la forme d'une bibliothèque écrite dans le langage de programmation fonctionnelle Haskell. Cette bibliothèque ne permet pas à elle seule de produire du son et doit donc être connectée à un moteur sonore. Par défaut, le moteur sonore utilisé est SuperDirt, un plug-in de SuperCollider. L'installation et la configuration de ces différentes technologies peuvent toutefois être complexes pour les nouveaux utilisateurs.

Strudel vient simplifier cette approche en permettant à l'utilisateur de créer de la musique directement dans son navigateur Web, sans avoir à installer de logiciels supplémentaires. Contrairement à TidalCycles, Strudel intègre directement un moteur sonore permettant de produire du son dans le navigateur.

### 1.3. Présentation de Strudel

Strudel est un environnement de live coding musical accessible directement à partir d'un navigateur Web. Contrairement à un environnement de développement traditionnel, Strudel permet à l'utilisateur d'écrire du code, de l'exécuter et d'entendre immédiatement le résultat de sa composition musicale, sans avoir à interrompre celle-ci pour apporter des modifications.

**Le REPL**

L'environnement principal de Strudel est appelé REPL (*Read-Eval-Print Loop*). Un REPL est un environnement de programmation interactif qui permet de lire le code saisi par l'utilisateur, de l'évaluer et de produire un résultat. Ce processus peut être répété continuellement, permettant ainsi à l'utilisateur d'expérimenter avec différentes instructions.

Dans le cas de Strudel, le résultat de l'évaluation du code est principalement une composition musicale. L'utilisateur peut modifier son code pendant que la musique joue, puis évaluer les nouvelles instructions afin de modifier la composition en cours.

Le REPL de Strudel est accessible à l'adresse suivante : [https://strudel.cc/](https://strudel.cc/).

**Premier exemple**

Afin de mieux comprendre le fonctionnement de Strudel, prenons l'exemple suivant :

```javascript
s("bd sd hh sd")
```

La fonction `s()` permet de sélectionner les sons qui seront joués. Dans cet exemple, nous utilisons trois sons de percussion différents :

- `bd` : Bass Drum (grosse caisse).
- `sd` : Snare Drum (caisse claire).
- `hh` : Hi-Hat (charleston).

Les quatre événements sonores sont répartis équitablement à l'intérieur d'un cycle. Une fois le code évalué, le pattern se répète continuellement jusqu'à ce que l'utilisateur arrête la lecture ou modifie sa composition.

Il est alors possible de modifier notre pattern en ajoutant de nouveaux sons ou en utilisant différentes fonctions. Par exemple :

```javascript
s("bd sd hh sd").fast(2)
```

La fonction `fast()` permet d'accélérer le pattern. Dans cet exemple, le pattern est joué deux fois à l'intérieur d'un même cycle.

Prenez bien en compte que Strudel fonctionne sur une base de cycles par seconde (CPS). Que vous ajoutiez davantage de sons à l'intérieur de la séquence passée à la fonction `s()` ou que vous utilisiez le modificateur `.fast()`, les événements sonores seront joués à une cadence plus rapide plutôt que d'allonger la durée du cycle. La durée de celui-ci reste donc la même tant que le tempo global de la composition n'est pas modifié.

L'une des particularités de Strudel est donc de permettre la manipulation de structures musicales à l'aide de fonctions. Plutôt que de placer manuellement chaque note ou chaque son sur une ligne du temps, comme dans un logiciel de production musicale traditionnel, l'utilisateur définit des patterns ainsi que les opérations qui leur seront appliquées.

Nous allons maintenant nous intéresser au fonctionnement interne de Strudel afin de comprendre comment ces instructions sont interprétées, transformées en événements musicaux, puis converties en signaux audio directement dans le navigateur.

## 2. Architecture et fonctionnement technique de Strudel

### 2.1. Vue d'ensemble de l'architecture

Strudel possède une architecture modulaire, c'est-à-dire que son fonctionnement repose sur plusieurs composants logiciels ayant chacun une responsabilité différente. Cette approche permet notamment de réutiliser certaines parties de Strudel dans d'autres applications JavaScript.

L'interface principale de Strudel, le REPL, utilise la bibliothèque CodeMirror comme éditeur de code. Lorsque l'utilisateur évalue son code, plusieurs opérations sont effectuées afin de transformer les instructions en événements musicaux.

Selon l'article scientifique *Strudel: Live Coding Patterns on the Web* de Felix Roos et Alex McLean, le fonctionnement du REPL peut être divisé en trois grandes étapes :

![Flux de contrôle du REPL de Strudel](/420-5G4/images/strudel-flux-repl-fr.png)

*Figure 1 — Flux de contrôle du REPL de Strudel.
Adaptation française de Roos et McLean (2023), p. 5.*

1. **Transpilation et évaluation du code :** lorsque l'utilisateur évalue son code, celui-ci est transpilé, puis exécuté afin de créer une instance de `Pattern`.
2. **Planification des événements :** pendant l'exécution du programme, le Scheduler interroge le pattern actif à intervalles réguliers afin de déterminer les événements à venir. Ces événements sont appelés `Haps` dans Strudel.
3. **Déclenchement des événements :** les événements générés sont transmis à la sortie sélectionnée à l'aide de la fonction `onTrigger()`.

Par défaut, Strudel utilise SuperDough comme moteur sonore. Celui-ci permet de jouer des échantillons sonores, de générer des sons à l'aide de synthétiseurs et d'appliquer différents effets audio en utilisant la Web Audio API du navigateur.

L'architecture de Strudel ne se limite toutefois pas à la production de sons dans le navigateur. Il est également possible de transmettre les événements vers d'autres sorties, notamment à l'aide des protocoles MIDI et OSC.

Nous allons maintenant approfondir le fonctionnement de chacun de ces composants afin de mieux comprendre le processus de transformation du code en signal audio.

### 2.2. Transpilation et évaluation du code

### 2.3. Représentation interne des patterns

### 2.4. Gestion temporelle et Scheduler

### 2.5. SuperDough

### 2.6. Web Audio API

## 3. Syntaxe et manipulation des patterns

### 3.1. La mini-notation

### 3.2. Les cycles et le tempo

### 3.3. Les échantillons sonores et les synthétiseurs

### 3.4. Les notes et les mélodies

### 3.5. Les fonctions de manipulation des patterns

### 3.6. Les effets sonores

### 3.7. La superposition de patterns

## 4. Intégration audiovisuelle avec Hydra

### 4.1. Présentation de Hydra

### 4.2. Fonctionnement technique

### 4.3. Génération et manipulation des visuels

### 4.4. Intégration de Hydra dans Strudel

### 4.5. Synchronisation des visuels avec l'audio

## 5. Avantages et limites

## 6. Conclusion

## 7. Références
