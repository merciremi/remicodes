---
layout: post
title: "Introduction à Git Bisect : retourvoyager dans le temps et dans les bugs"
date: 2026-12-05
excerpt: "Même avec une excellente couverture de tests, vous ne pouvez pas tout tester. Alors, le jour où vous introduisez un bug dans votre application, git bisect vous aide à remonter jusqu'à l'origine de votre régression."
lang: fr
permalink: /fr/introduction-git-bisect/
translation_key: how-to-use-git-bisect
translation_service: "Opus 5.5"
translation_date: 2026-12-05
---

> ## TL;DR : Comment utiliser git bisect pour trouver un bug ?
>
> `git bisect` est un super outil pour retrouver le commit qui a introduit un bug dans votre application. **Il fait une recherche binaire dans vos commits : au lieu de les vérifier un par un, il saute au milieu d'un intervalle et le coupe en deux à chaque étape.** Dans mon exemple, je pars d'une branche `main` cassée et d'un commit dont je sais qu'il fonctionnait, et `git bisect` me mène au premier commit fautif en quelques étapes.
>
> - **Donnez-lui un intervalle** : `git bisect start`, puis `git bisect bad` pour le HEAD actuel, qui ne fonctionne pas, et `git bisect good <commit sha>` pour le dernier commit connu qui fonctionnait.
> - **Testez vraiment votre application à chaque étape**, puis répondez `git bisect good` ou `git bisect bad`. Ne répondez pas selon vos intuitions : vous finiriez au commit que vous soupçonniez déjà. Utilisez `git bisect skip` si vous ne pouvez pas tester un commit.
> - **Lancez `git bisect reset` une fois le premier commit fautif trouvé**, pour revenir sur votre branche.
{:.tldr}

Même avec une excellente [couverture de tests](/topics/rspec/), vous ne pouvez pas tout tester.

Un jour, vous introduirez une régression dans votre application, et vous ne la remarquerez pas tout de suite. Quand vous vous rendrez enfin compte que votre fonctionnalité est cassée, vous aurez du mal à savoir où et quand c'est arrivé. Et c'est encore plus dur quand plusieurs personnes travaillent sur la même application.

C'est le moment de faire connaissance avec __`git bisect`__.

Prêt·e à voyager dans le temps à travers votre application ?

## La méthode inefficace : vérifier chaque commit, un par un

Il y a quelques années, la situation décrite plus haut m'est arrivée.

Mon premier réflexe a été de parcourir la liste des commits et de chercher, l'un après l'autre, ce qui avait pu tout casser. J'ai enchaîné les hypothèses au hasard pendant une heure avant d'abandonner.

Parcourir vos commits du plus récent au plus ancien, c'est un exemple concret de recherche [quadratique](https://jvns.ca/blog/2021/09/10/hashmaps-make-things-fast/){:target="\_blank"}.

Ça peut marcher si vous n'avez que quelques commits. Mais plus vous avez de commits à vérifier, plus ça prend un temps exponentiellement[^1] long.

`git bisect`, lui, parcourt votre liste de commits avec un algorithme de recherche dichotomique (_binary search_, en anglais). Et c'est rapide !

D'accord, mais c'est quoi une recherche dichotomique ?

Une recherche dichotomique part d'une liste triée. Au lieu de vérifier les éléments un par un, du premier au dernier, l'algorithme saute directement à l'élément du milieu.

Selon la condition de votre recherche, l'algorithme va :
- renvoyer l'élément courant
- inspecter la moitié gauche de votre liste
- inspecter la moitié droite de votre liste

À chaque itération, l'algorithme vérifie donc l'élément central d'une liste qui ne cesse de rétrécir.

Une recherche dichotomique ne vérifie donc pas tous les éléments de la liste. Seulement une fraction d'entre eux.

`git bisect` fonctionne de la même façon. Votre historique de commits est « trié », lui aussi : tous les commits avant le commit fautif sont bons, tous ceux d'après sont mauvais.

## La méthode efficace : `git bisect`

En ce moment, votre application ne fonctionne pas comme prévu. Mais vous savez qu'il y a deux mois, elle marchait très bien. Quelque part dans votre liste de commits, vous avez introduit une régression.

Le problème ? Vous ne savez pas quand.

Un de vos commits marque une séparation dans l'histoire de votre application :
- Avant ce commit fautif, votre application fonctionnait bien.
- Après ce commit fautif, votre application plante.

`git bisect` s'appuie sur la recherche dichotomique pour retrouver le commit qui a introduit la régression.

La commande prend comme intervalle le commit « bad » le plus récent et le dernier commit « good » connu.

`git bisect` choisit un commit au milieu de cet intervalle et vous demande s'il est « good » ou « bad ». Il continue de réduire l'intervalle jusqu'à trouver le commit exact qui a introduit le changement.

Essayons :

```
➜  my-app git:(main) ✗ git bisect start
➜  my-app git:(main|BISECTING) ✗ git bisect bad
➜  my-app git:(main|BISECTING) ✗ git bisect good ae998022
Bisecting: 4 revisions left to test after this (roughly 4 steps)
[02ca345f3e29217bb6553] Refactor the asset pipeline
```
Dans le détail :
- `git bisect start` vous fait entrer dans le mode `bisect`.
- `git bisect bad` : indique à `bisect` que le HEAD actuel ne fonctionne pas.
- `git bisect good <commit sha>` : indique à `bisect` le dernier commit connu qui fonctionnait.
- `Bisecting: 4 revisions left...` : le nombre de commits qu'il reste à tester, et une estimation du nombre d'étapes restantes.
- `[02ca345f3e29217bb6553] Refactor...` : le commit dans l'état duquel se trouve actuellement votre application.

Au lieu de vérifier les commits un par un, `git bisect` saute au commit du milieu de votre liste (ici, le commit `02ca345f3e29217bb6553`) et __remet votre application dans l'état où elle était à ce moment-là__. Pas mal, non ?

Vous devez maintenant interagir avec votre application. Lancez vos tests. Allez essayer la fonctionnalité défaillante dans votre environnement local. Je répète : allez vérifier votre application. Cliquez quelque part !

Pourquoi j'insiste autant ? Parce que la première fois que j'ai utilisé `bisect`, j'avais une idée préconçue du commit qui avait introduit le bug. Au lieu de tester mon application à chaque étape, j'ai dit à `git bisect` ce que j'imaginais être son état. Je me suis retrouvé dans une boucle autoréférentielle qui m'a mené… au commit que je soupçonnais dès le départ mais qui n'était pas vraiment le fautif.

Une fois que j'ai utilisé `git bisect` correctement, j'ai compris que je m'étais bien trompé sur le commit fautif.

Revenons à notre `bisect`.

```
➜  my-app git:(main) ✗ git bisect start
➜  my-app git:(main|BISECTING) ✗ git bisect bad
➜  my-app git:(main|BISECTING) ✗ git bisect good ae998022
Bisecting: 4 revisions left to test after this (roughly 4 steps)
[02ca345f3e29217bb6553] Refactor the asset pipeline

➜  my-app git:((02ca345f3...)|BISECTING) ✗ git bisect bad
Bisecting: 11 revisions left to test after this (roughly 3 steps)
[76c502e15dba8ac5b] Add new feature
```

Votre application tourne actuellement dans l'état du commit `02ca345f3e29217bb6553`.

Si l'application est présentement défaillante, c'est que le bug a été introduit plus tôt. Quand vous tapez `git bisect bad`, `git bisect` note que votre application ne fonctionne pas dans cet état, puis saute au commit du milieu de la moitié gauche de notre intervalle (c'est-à-dire les commits plus anciens).

```
                        Si ce commit est « bad »,
                  git bisect inspecte la moitié gauche.
                                    │
                                    ▼
passé o----o----o----o----o----o----o----o----o----o----o----o----o--> futur
      └──────────────┬──────────────┘
           suite de la recherche

      ▲                                                           ▲
      │                                                           │
      dernier commit                                 dernier commit
      « good » connu                                   (le « bad »)
```

Si l'application fonctionne bien dans cet état, `git bisect good` pousse `git bisect` à explorer la moitié droite de notre intervalle (c'est-à-dire les commits plus récents).

```
                       Si ce commit est « good »,
                  git bisect inspecte la moitié droite.
                                    │
                                    ▼
passé o----o----o----o----o----o----o----o----o----o----o----o----o--> futur
                                    └──────────────┬──────────────┘
                                         suite de la recherche

      ▲                                                           ▲
      │                                                           │
      dernier commit                                 dernier commit
      « good » connu                                   (le « bad »)
```

Répétez jusqu'à ce qu'il ne reste plus aucune révision.

```
➜  my-app git:(main) ✗ git bisect start
➜  my-app git:(main|BISECTING) ✗ git bisect bad
➜  my-app git:(main|BISECTING) ✗ git bisect good ae998022
Bisecting: 4 revisions left to test after this (roughly 4 steps)
[02ca345f3e29217bb6553] Refactor the asset pipeline

➜  my-app git:((02ca345f3...)|BISECTING) ✗ git bisect bad
Bisecting: 11 revisions left to test after this (roughly 3 steps)
[76c502e15dba8ac5b] Add new feature

➜  my-app git:((76c502e15...)|BISECTING) ✗ git bisect bad
Bisecting: 3 revisions left to test after this (roughly 2 steps)
[e7e6f2ab20a7f9b] Merge branch 'new-payment-system' into 'main'

➜  my-app git:((e7e6f2ab2...)|BISECTING) ✗ git bisect bad
Bisecting: 1 revision left to test after this (roughly 1 step)
[4a6d8943db4e2d] Change CORS

➜  my-app git:((4a6d8943d...)|BISECTING) ✗ git bisect bad
Bisecting: 0 revisions left to test after this (roughly 1 step)
[996e5a376c7b9] Update GEMFILE

➜  my-app git:((a7c40a681...)|BISECTING) ✗ git bisect bad
a7c40a6818c34f1ea1 is the first bad commit
commit a7c40a6818c34f1ea1
Merge: xxx xxx
Author: Remi Mercier
Date:   Tue Aug 3 13:51:20 2021 +0000
```

Petite parenthèse : si vous devez essayer votre application à la main, c'est sans doute qu'il vous manque un test quelque part. Dans mon cas, le problème aurait demandé un test d'intégration et des _mocks_ pour simuler les réponses entre deux services.

Bref, `git bisect`, c'est tellement plus rapide que de chercher à l'aveugle !

Une fois le premier commit fautif trouvé, lancez `git bisect reset` pour sortir du mode `bisect` et revenir sur la branche où vous étiez avant `git bisect start` (ici, `main`).

Si vous ne pouvez pas essayer le commit que `git bisect` vous propose, utilisez `git bisect skip` : `git bisect` choisira un autre commit à proximité.

Envie d'aller plus loin ? Jetez un œil à la documentation officielle de [git bisect](https://git-scm.com/docs/git-bisect){:target="\_blank"}.

À bientôt,

Rémi - [@remi@ruby.social](https://ruby.social/@remi)

[^1]: Le temps d'exécution d'une recherche quadratique est proportionnel au carré de la taille de ses données d'entrée. 10 fois plus de données, 100 fois plus de temps. D'où sa notation grand O : `O(n^2)`.
