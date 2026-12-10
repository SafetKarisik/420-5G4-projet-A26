---
title: "Atelier pratique"
---

<style>
details summary {
  color: red;
  cursor: pointer;
  font-weight: bold;
  list-style: none;
}

details summary::-webkit-details-marker {
  display: none;
}

details summary::before {
  content: "▶ ";
  display: inline-block;
  transition: transform 0.2s;
}

details[open] summary::before {
  content: "▼ ";
}
</style>

## Objectifs pédagogiques

À la fin de cet atelier, l'étudiant sera capable de :

- Comprendre le fonctionnement général du live coding musical avec Strudel et du live coding visuel avec Hydra.

- Utiliser la syntaxe de Strudel et la mini-notation pour créer des séquences musicales.

- Créer et modifier des patterns rythmiques à l'aide de différents échantillons sonores.

- Composer des lignes de basse et des mélodies.

- Manipuler plusieurs patterns afin de produire des sons simultanément.

- Utiliser des effets audio pour modifier le rendu sonore.

- Utiliser Hydra pour générer des formes, des motifs et des compositions visuelles animées.

- Modifier les couleurs, les formes et les mouvements à l'aide de différentes fonctions visuelles.

- Combiner plusieurs sources visuelles et utiliser des effets pour créer des compositions originales.

- Explorer les possibilités de réaction des visuels aux données audio.

- Combiner Strudel et Hydra afin de réaliser une création audiovisuelle complète.

- Expérimenter, modifier et corriger du code en temps réel pour développer sa créativité.

## Prérequis

Avant de commencer cet atelier, l'étudiant devrait :

- Posséder des connaissances informatiques de base.

- Être capable d'utiliser un navigateur Web.

- Avoir accès à une connexion Internet.

- Connaître les notions élémentaires de programmation, notamment les instructions, les chaînes de caractères et la syntaxe.

- Avoir accès au site Web de Strudel : https://strudel.cc/.

- Avoir accès au site Web de Hydra : https://hydra.ojack.xyz/.

**Aucune connaissance approfondie en théorie musicale ou en programmation visuelle n'est nécessaire.** Les exercices permettront de découvrir progressivement la création musicale et visuelle à l'aide du code.

**Note :** Des solutions seront proposées, mais cela ne signifie pas que votre propre pratique est incorrecte. Plusieurs solutions sont possibles pour chaque exercice, puisque ceux-ci laissent place à votre imagination et à votre créativité. Les solutions présentées ici ne sont que des exemples parmi plusieurs possibilités.

## **Exercices Strudel** 
## Exercice 1 - Premier pattern

### Notions nécessaires
    s() : permet de jouer des sons.

    bd : grosse caisse (Bass Drum).

    sd : caisse claire (Snare Drum).

    hh : charleston (Hi-Hat).

    Les espaces : séparent les événements d'une séquence.

    ~ : représente un silence.

    , : permet de jouer plusieurs séquences simultanément.

### Exemple :
```javascript
s("bd ~ sd ~, hh hh hh hh")
```

### Consignes
Créer un pattern musical qui respecte les conditions suivantes :

- Utiliser au moins trois sons différents.

- Créer deux séquences d'au moins quatre événements chacune.

- Ajouter au moins deux silences avec ~.

- Faire jouer les deux séquences simultanément avec une virgule.

- Tester le résultat dans Strudel.

**Objectif :** créer un premier rythme en utilisant les sons, les séquences et les silences.

<details>
<summary>
    Cliquez pour voir une solution possible
</summary>

<div style="background-color: #eeeeee; padding: 15px; border-radius: 8px;">

### Solution exercice 1

```javascript
s("bd ~ sd ~, hh hh hh hh")
```

#### Explication

bd : grosse caisse.

sd : caisse claire.

hh : charleston.

~ : silence.

, : joue les deux séquences simultanément.

</div>
</details>

## Exercice 2 - Création d'un rythme

### Notions nécessaires
    * : permet de répéter un son plusieurs fois dans un cycle.

    *2 : répète le son deux fois.

    *4 : répète le son quatre fois.

    Les valeurs peuvent être différentes pour chaque son.

### Exemple :
```javascript
s("bd*2, sd, hh*4")
```

### Consignes
Créer un pattern musical qui respecte les conditions suivantes :

- Utiliser au moins trois sons différents.

- Réutiliser la virgule , pour jouer deux séquences simultanément.

- Utiliser * sur au moins deux sons différents.

- Utiliser deux valeurs de répétition différentes (ex. *2 et *4).

- Tester le résultat dans Strudel.

**Objectif :** apprendre à répéter des sons et à varier leur vitesse pour créer un rythme plus dynamique.

<details>
<summary>
    Cliquez pour voir une solution possible
</summary>

<div style="background-color: #eeeeee; padding: 15px; border-radius: 8px;">

### Solution exercice 2

```javascript
s("bd*2, sd*2, hh*4")
```

#### Explication

bd*2 : répète la grosse caisse deux fois.

sd*2 : répète la caisse claire deux fois.

hh*4 : répète le charleston quatre fois.

</div>
</details>


## Exercice 3 - Création d'une basse

### Notions nécessaires
    note() : permet de jouer des notes musicales.

    c2, g1, f2 : représentent des notes graves.

    .sound() : permet de choisir le son utilisé.

    gm_acoustic_bass : son de basse acoustique.

    ~ : représente un silence.

### Exemple :
```javascript
note("c2 ~ g1 ~")
.sound("gm_acoustic_bass")
```

### Consignes
Créer une ligne de basse qui respecte les conditions suivantes :

- Utiliser au moins quatre notes.

- Utiliser des notes graves (ex. c2, g1, f2).

- Ajouter au moins deux silences avec ~.

- Utiliser le son gm_acoustic_bass.

- Tester le résultat dans Strudel.

**Objectif :** créer une ligne de basse en utilisant des notes graves et des silences pour accompagner un rythme.

<details>
<summary>
    Cliquez pour voir une solution possible
</summary>

<div style="background-color: #eeeeee; padding: 15px; border-radius: 8px;">

### Solution exercice 3

```javascript
note("c2 ~ g1 ~ f2 ~ g1 ~")
.sound("gm_acoustic_bass")
```

#### Explication

Joue quatre notes graves.

Utilise des silences entre les notes.

Utilise le son de basse acoustique.

</div>
</details>


## Exercice 4 - Création d'une mélodie

### Notions nécessaires
    .lpf() : permet d'appliquer un filtre passe-bas.

    200 : donne un son plus sourd.

    800 : laisse passer davantage de fréquences aiguës.

    .sound() : permet de choisir le son utilisé.

    note() : permet de jouer des notes musicales.

### Exemple :
```javascript
note("c3 e3 g3 e3")
.sound("sawtooth")
.lpf(800)
```

### Consignes
Modifier le pattern musical pour respecter les conditions suivantes :

- Utiliser au moins quatre notes différentes.

- Utiliser le son sawtooth.

- Ajouter un filtre passe-bas avec .lpf().

- Tester au moins deux valeurs différentes pour le filtre (ex. 200 et 800).

- Écouter et comparer les différences entre les deux résultats.

**Objectif :** découvrir les effets sonores et comprendre comment un filtre peut modifier le son d'un pattern musical.

<details>
<summary>
    Cliquez pour voir une solution possible
</summary>

<div style="background-color: #eeeeee; padding: 15px; border-radius: 8px;">

### Solution exercice 4

```javascript
note("c3 e3 g3 e3")
.sound("sawtooth")
.lpf(800)
```

#### Explication

Pour comparer l'effet du filtre, essaie ensuite de remplacer 800 par 200.

</div>
</details>


## Exercice 5 - Effets audio

### Notions nécessaires
    .room() : permet d'ajouter de la réverbération.

    0 : aucun effet de réverbération.

    0.5 : réverbération modérée.

    1 : réverbération plus prononcée.

    .delay() : permet d'ajouter un effet d'écho.

### Exemple :
```javascript
s("bd sd hh*4")
.room(0.5)
```

### Consignes
Modifier le pattern musical pour respecter les conditions suivantes :

- Utiliser au moins trois sons différents.

- Ajouter un effet de réverbération avec .room().

- Tester au moins deux valeurs différentes pour .room().

- Ajouter un effet d'écho avec .delay().

- Écouter et comparer les différences entre les résultats.

**Objectif :** apprendre à utiliser la réverbération et l'écho pour donner plus de profondeur à un pattern musical.

<details>
<summary>
    Cliquez pour voir une solution possible
</summary>

<div style="background-color: #eeeeee; padding: 15px; border-radius: 8px;">

## Solution exercice 5

```javascript
s("bd sd hh*4")
.room(0.5)
.delay(0.25)
```

#### Explication

.room(0.5) ajoute de la réverbération.

.delay(0.25) ajoute un effet d'écho.

</div>
</details>


## Exercice 6 - Composition musicale complète

### Notions nécessaires
    .pan() : permet de positionner un son dans l'espace stéréo.

    0 : place le son complètement à gauche.

    0.5 : place le son au centre.

    1 : place le son complètement à droite.

    .gain() : permet de modifier le volume d'un son.

    , : permet de jouer plusieurs séquences simultanément.

    * : permet de répéter un son plusieurs fois.

    ~ : représente un silence.

    .room() : ajoute de la réverbération.

    .delay() : ajoute un effet d'écho.

## Exemple :
```javascript
s("bd ~ bd ~, sd ~ sd ~, hh*4")
.pan("0 0.5 1")
.gain(0.8)
.room(0.3)
```

## Consignes
Créer un pattern musical qui respecte les conditions suivantes :

- Utiliser au moins quatre sons différents.

- Créer au moins trois séquences qui jouent simultanément.

- Utiliser * pour répéter au moins deux sons.

- Ajouter des silences avec ~ dans au moins une séquence.

- Utiliser .pan() pour répartir les sons dans l'espace stéréo.

- Placer au moins un son à gauche (0).

- Placer au moins un son au centre (0.5).

- Placer au moins un son à droite (1).

- Utiliser .gain() pour modifier le volume d'au moins deux séquences.

- Ajouter un effet .room() pour donner de la profondeur au rythme.

- Ajouter un effet .delay() sur une séquence pour créer un effet d'écho.

- Tester différentes valeurs de volume, de panoramique et d'effets.

- S'assurer que les différentes séquences fonctionnent bien ensemble.

- Tester et ajuster le résultat dans Strudel.

**Objectif :** créer un pattern musical complet et équilibré en combinant plusieurs séquences, le panoramique stéréo, le contrôle du volume et différents effets sonores.

<details>
<summary>
    Cliquez pour voir une solution possible
</summary>

<div style="background-color: #eeeeee; padding: 15px; border-radius: 8px;">

## Solution exercice 6

```javascript
stack(
  s("bd ~ bd ~")
    .pan(0.5)
    .gain(1)
    .room(0.2),

  s("sd ~ sd ~")
    .pan(1)
    .gain(0.7)
    .delay(0.25),

  s("hh*4")
    .pan(0)
    .gain(0.4)
    .room(0.3),

  s("oh*2 ~")
    .pan(0.5)
    .gain(0.5)
    .delay(0.3)
)
```

#### Explication

Première séquence : la grosse caisse (bd) joue au centre avec un volume normal et une légère réverbération.

Deuxième séquence : la caisse claire (sd) est placée à droite avec un volume réduit et un effet d'écho.

Troisième séquence : le charleston (hh) joue quatre fois et est placé à gauche avec un volume plus faible.

Quatrième séquence : le charleston ouvert (oh) est répété deux fois, placé au centre et accompagné d'un effet d'écho.

</div>
</details>


## **Exercices Hydra** 
## Exercice 7 - Découverte des formes

### Notions nécessaires
    osc() : génère un motif visuel composé d'ondes.

    .out() : affiche le résultat visuel à l'écran.

    .color() : permet de modifier les couleurs.

    render() : permet de choisir la sortie visuelle à afficher.

### Exemple :
```javascript
osc(10, 0.1, 1)
  .color(1, 0.2, 0.5)
  .out()
```

### Consignes
Créer une composition visuelle qui respecte les conditions suivantes :

- Utiliser osc() pour générer un motif.

- Modifier la fréquence du motif.

- Utiliser .color() pour changer les couleurs.

- Tester différentes valeurs pour observer les changements.

- Afficher le résultat avec .out().

**Objectif :** découvrir comment générer des formes et modifier leur apparence avec Hydra.

<details>
<summary>
    Cliquez pour voir une solution possible
</summary>

<div style="background-color: #eeeeee; padding: 15px; border-radius: 8px;">

## Solution exercice 7

```javascript
osc(20, 0.15, 1.2)
  .color(0.2, 0.5, 1)
  .out()
```

#### Explication

osc(20, 0.15, 1.2) : génère un motif d'ondes avec une fréquence de 20.

.color(0.2, 0.5, 1) : modifie les couleurs du motif.

.out() : affiche le résultat à l'écran.

</div>
</details>


## Exercice 8 - Couleurs et mouvements

### Notions nécessaires
    shape() : génère des formes géométriques.

    .rotate() : permet de faire pivoter une forme.

    .scale() : permet de modifier la taille d'une forme.

    .color() : permet de modifier les couleurs.

    .out() : affiche le résultat visuel.

### Exemple :
```javascript
shape(5, 0.4, 0.01)
  .rotate(0.5)
  .scale(1.2)
  .color(0.2, 0.8, 1)
  .out()
```

### Consignes
Créer une composition visuelle qui respecte les conditions suivantes :

- Utiliser shape() pour créer une forme géométrique.

- Modifier le nombre de côtés de la forme.

- Utiliser .rotate() pour modifier son orientation.

- Utiliser .scale() pour changer sa taille.

- Choisir une couleur avec .color().

- Tester différentes valeurs pour créer plusieurs résultats visuels.

**Objectif :** apprendre à transformer des formes géométriques et à créer des compositions colorées.

<details>
<summary>
    Cliquez pour voir une solution possible
</summary>

<div style="background-color: #eeeeee; padding: 15px; border-radius: 8px;">

## Solution exercice 8

```javascript
shape(8, 0.5, 0.02)
  .rotate(0.8)
  .scale(1.5)
  .color(0.2, 0.8, 1)
  .out()
```

#### Explication

shape(8, 0.5, 0.02) : crée une forme géométrique à huit côtés.

.rotate(0.8) : fait pivoter la forme.

.scale(1.5) : agrandit la forme.

.color(0.2, 0.8, 1) : applique une couleur bleutée.

.out() : affiche le résultat.

</div>
</details>


## Exercice 9 - Création d'une composition visuelle animée

### Notions nécessaires
    osc() : génère des motifs à partir d'ondes.

    shape() : génère des formes géométriques.

    noise() : génère des motifs aléatoires.

    .color() : modifie les couleurs.

    .rotate() : fait pivoter un motif.

    .scale() : modifie la taille d'un motif.

    .blend() : permet de mélanger deux sources visuelles.

    .modulate() : permet de déformer une source à l'aide d'une autre.

    .out() : affiche le résultat visuel.

### Exemple :
```javascript
osc(10, 0.1, 1)
  .color(1, 0.2, 0.5)
  .blend(
    shape(6, 0.4, 0.01)
      .rotate(0.5)
      .scale(1.5)
  )
  .modulate(noise(3, 0.2), 0.2)
  .out()
```

### Consignes
Créer une composition visuelle qui respecte les conditions suivantes :

- Utiliser au moins deux sources visuelles différentes.

- Combiner osc() et shape() dans la composition.

- Ajouter noise() pour produire une texture ou une déformation.

- Utiliser .blend() pour mélanger deux sources visuelles.

- Utiliser .modulate() pour déformer une source.

- Modifier les couleurs avec .color().

- Ajouter une rotation avec .rotate().

- Modifier la taille d'au moins une source avec .scale().

- Tester différentes valeurs pour obtenir un résultat original.

- Afficher la composition finale avec .out().

**Objectif :** créer une composition visuelle animée et originale en combinant plusieurs sources, transformations et effets dans Hydra.

<details>
<summary>
    Cliquez pour voir une solution possible
</summary>

<div style="background-color: #eeeeee; padding: 15px; border-radius: 8px;">

## Solution exercice 9

```javascript
osc(15, 0.1, 1)
  .color(1, 0.2, 0.5)
  .blend(
    shape(6, 0.4, 0.01)
      .rotate(0.5)
      .scale(1.5)
  )
  .modulate(noise(3, 0.2), 0.3)
  .out()
```

#### Explication

osc(15, 0.1, 1) : génère un motif d'ondes animé.

.color(1, 0.2, 0.5) : donne une couleur rose au motif.

shape(6, 0.4, 0.01) : crée une forme géométrique à six côtés.

.rotate(0.5) : fait pivoter la forme.

.scale(1.5) : agrandit la forme.

.blend() : mélange le motif d'ondes et la forme géométrique.

.modulate(noise(3, 0.2), 0.3) : utilise le bruit pour déformer le résultat.

.out() : affiche la composition finale.

</div>
</details>


## **Exercice récapitulatif**

### Consignes supplémentaires
Pour faire fonctionner Strudel et Hydra dans le même éditeur :

Commencez par initialiser Hydra en ajoutant cette ligne au début de votre code :

```javascript
await initHydra()
```

Ajoutez ensuite votre code Hydra pour créer les visuels.

Ajoutez finalement votre code Strudel pour créer la musique.

Exécutez le code afin de faire fonctionner les deux en même temps.

**Important :** Respectez cet ordre : initialisation d'Hydra, code Hydra, puis code Strudel.


## Exercice 10 - Création d'une expérience audiovisuelle

### Notions nécessaires

#### Strudel :
    s() : permet de jouer des sons.

    note() : permet de jouer des notes musicales.

    * : permet de répéter des sons.

    ~ : représente un silence.

    .gain() : permet de modifier le volume.

    .room() et .delay() : permettent d'ajouter des effets sonores.

#### Hydra :
    osc() : génère des motifs visuels.

    shape() : génère des formes géométriques.

    noise() : génère des motifs aléatoires.

    .color() : permet de modifier les couleurs.

    .rotate() : permet de faire pivoter un motif.

    .scale() : permet de modifier la taille d'un motif.

    .blend() : permet de mélanger des sources visuelles.

    a.fft : permet d'utiliser les données de fréquence audio pour influencer les visuels.

    .out() : affiche le résultat visuel.

### Exemple :

#### Code Strudel :
```javascript
s("bd*2, sd, hh*4")
  .room(0.3)
  .gain(0.8)
```

#### Code Hydra :
```javascript
osc(10, 0.1, 1)
  .color(1, 0.2, 0.5)
  .modulate(
    noise(3),
    () => a.fft[0] * 0.5
  )
  .out()
```

### Consignes
Créer une expérience audiovisuelle qui respecte les conditions suivantes :

- Partie musicale (Strudel) :

- Créer un rythme contenant au moins trois sons différents.

- Utiliser au moins deux séquences simultanées.

- Ajouter des répétitions et des silences.

- Utiliser au moins un effet sonore, comme .room() ou .delay().

- Ajuster le volume avec .gain().

- Partie visuelle (Hydra) :

- Utiliser au moins deux sources visuelles différentes.

- Modifier les couleurs et les formes.

- Ajouter au moins une transformation, comme .rotate() ou .scale().

- Utiliser .blend() ou .modulate() pour combiner ou déformer les visuels.

- Faire réagir les visuels aux données audio avec a.fft.

**Objectif :** réutiliser les notions apprises dans Strudel et Hydra afin de créer une expérience audiovisuelle originale qui combine musique et visuels réactifs au son.

<details>
<summary>
    Cliquez pour voir une solution possible
</summary>

<div style="background-color: #eeeeee; padding: 15px; border-radius: 8px;">

## Solution exercice 10

### Code Strudel

```javascript
s("bd*2 ~ sd ~, hh*4, oh*2 ~")
  .room(0.4)
  .delay(0.2)
  .gain(0.8)
```

#### Explication

bd*2 : répète la grosse caisse deux fois.

sd : ajoute la caisse claire.

hh*4 : répète le charleston quatre fois.

oh*2 : répète le charleston ouvert deux fois.

~ : ajoute des silences.

.room(0.4) : ajoute de la réverbération.

.delay(0.2) : ajoute un effet d'écho.

.gain(0.8) : réduit légèrement le volume.

### Code Hydra

```javascript
await initHydra({ detectAudio: true })
a.setBins(4)
a.setSmooth(0.8)
a.show()

osc(12, 0.1, 1)
  .color(1, 0.2, 0.5)
  .blend(
    shape(6, 0.4, 0.01)
      .rotate(0.5)
      .scale(1.5)
  )
  .modulate(
    noise(3, 0.2),
    () => a.fft[0] * 0.5
  )
  .out()
```

#### Explication

a.setBins(4) : divise le signal audio en quatre bandes de fréquences.

a.setSmooth(0.8) : rend les réactions visuelles plus fluides.

a.show() : affiche les informations audio détectées.

osc(12, 0.1, 1) : génère un motif d'ondes animé.

.color(1, 0.2, 0.5) : modifie les couleurs.

shape(6, 0.4, 0.01) : ajoute une forme géométrique.

.rotate(0.5) et .scale(1.5) : transforment la forme.

.blend() : mélange les deux sources visuelles.

.modulate() : déforme le résultat à l'aide de noise().

a.fft[0] : récupère les données de la première bande de fréquence audio pour influencer la déformation.

.out() : affiche le résultat final.

</div>
</details>