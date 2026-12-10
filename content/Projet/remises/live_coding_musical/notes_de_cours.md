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

** 2009 - Tidal Cycle

## Présentation de Strudel

## Architecture et fonctionnement technique

## Syntaxe et mini-notation

## Patterns, cycles et tempo

## Échantillons sonores et synthétiseurs

## Effets audio et manipulation des patterns

## Avantages et limites

## Conclusion

## Références