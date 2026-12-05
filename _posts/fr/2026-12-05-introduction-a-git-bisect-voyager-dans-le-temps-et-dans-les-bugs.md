---
layout: post
title: "Git bisect : retrouver le commit qui a introduit un bug"
date: 2026-12-05
excerpt: "Votre application est cassée et vous ignorez depuis quand ? git bisect retrouve le commit fautif par recherche dichotomique, en quelques étapes."
lang: fr
permalink: /fr/introduction-git-bisect/
translation_key: how-to-use-git-bisect
translation_service: "Opus 5.5"
translation_date: 2026-12-05
---

> ## TL;DR : Comment utiliser git bisect pour trouver un bug ?
>
> `git bisect` est un super outil pour retrouver le commit qui a introduit un bug dans votre application. **Il fait une recherche dichotomique dans vos commits : au lieu de les vérifier un par un, il saute au milieu d'un intervalle et le coupe en deux à chaque étape.** Dans mon exemple, je pars d'une branche `main` cassée et d'un commit dont je sais qu'il fonctionnait, et `git bisect` me mène au premier commit fautif en quelques étapes.
>
> - **Donnez-lui un intervalle** : `git bisect start`, puis `git bisect bad` pour le HEAD actuel, qui ne fonctionne pas, et `git bisect good <commit sha>` pour le dernier commit connu qui fonctionnait.
> - **Testez vraiment votre application à chaque étape**, puis répondez `git bisect good` ou `git bisect bad`. Ne répondez pas selon vos intuitions : vous finiriez au commit que vous soupçonniez déjà. Utilisez `git bisect skip` si vous ne pouvez pas tester un commit, ou laissez `git bisect run` lancer un test à votre place.
>
> La liste des commandes : 
>
> - **Lancez `git bisect reset` une fois le premier commit fautif trouvé**, pour revenir sur votre branche.
{:.tldr}

Même avec une excellente [couverture de tests](/fr/tags/testing/), vous ne pouvez pas tout tester.

Un jour, vous introduirez une régression dans votre application, et vous ne la remarquerez pas tout de suite. Quand vous vous rendrez enfin compte que votre fonctionnalité est cassée, vous aurez du mal à savoir où et quand c'est arrivé. Et c'est encore plus dur quand plusieurs personnes travaillent sur la même application.

C'est le moment de faire connaissance avec __`git bisect`__, une commande Git qui retrouve, par recherche dichotomique, le commit qui a introduit un bug.

Prêt·e à voyager dans le temps à travers votre application ?

## La méthode inefficace : vérifier chaque commit, un par un

Il y a quelques années, la situation décrite plus haut m'est arrivée.

Mon premier réflexe a été de parcourir la liste des commits et de chercher, l'un après l'autre, ce qui avait pu tout casser. J'ai enchaîné les hypothèses au hasard pendant une heure avant d'abandonner.

Parcourir vos commits un par un, du plus récent au plus ancien, c'est une recherche _linéaire_ : le temps de recherche grandit au même rythme que le nombre de commits.

Ça peut marcher si vous n'avez que quelques commits. Mais avec 1 000 commits à vérifier, il vous faudra jusqu'à 1 000 essais.

`git bisect`, lui, parcourt votre liste de commits avec un algorithme de recherche dichotomique (_binary search_, en anglais). Et c'est rapide : pour 1 000 commits, une dizaine d'étapes suffisent[^1].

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

## Démarrer : `git bisect start`, `bad` et `good`

Essayons :

```zsh
➜  my-app git:(main) git bisect start
status: waiting for both good and bad commits
➜  my-app git:(main|BISECTING) git bisect bad
status: waiting for good commit(s), bad commit known
➜  my-app git:(main|BISECTING) git bisect good 280b51e2
Bisecting: 7 revisions left to test after this (roughly 3 steps)
[acddd382bd8b469121ac783f49854595707c3417] Fix typo in footer
```
Dans le détail :
- `git bisect start` vous fait entrer dans le mode `bisect`.
- `git bisect bad` : indique à `bisect` que le HEAD actuel ne fonctionne pas.
- `git bisect good 280b51e2` : indique à `bisect` le dernier commit connu qui fonctionnait.
- `Bisecting: 7 revisions left...` : le nombre de commits qu'il reste à tester, et une estimation du nombre d'étapes restantes.
- `[acddd382...] Fix typo...` : le commit dans l'état duquel se trouve actuellement votre application.

Au lieu de vérifier les commits un par un, `git bisect` saute au commit du milieu de votre liste (ici, le commit `acddd382bd8b469121ac783f49854595707c3417`) et __remet votre application dans l'état où elle était à ce moment-là__. Pas mal, non ?

## Tester chaque commit proposé

Vous devez maintenant interagir avec votre application. Lancez vos tests. Allez essayer la fonctionnalité défaillante dans votre environnement local. Je répète : allez vérifier votre application. Cliquez quelque part !

Pourquoi j'insiste autant ? Parce que la première fois que j'ai utilisé `bisect`, j'avais une idée préconçue du commit qui avait introduit le bug. Au lieu de tester mon application à chaque étape, j'ai dit à `git bisect` ce que j'imaginais être son état. Je me suis retrouvé dans une boucle autoréférentielle qui m'a mené… au commit que je soupçonnais dès le départ mais qui n'était pas vraiment le fautif.

Une fois que j'ai utilisé `git bisect` correctement, j'ai compris que je m'étais bien trompé sur le commit fautif.

## Comment `git bisect` réduit l'intervalle

Revenons à notre `bisect`.

```zsh
➜  my-app git:(main) git bisect start
status: waiting for both good and bad commits
➜  my-app git:(main|BISECTING) git bisect bad
status: waiting for good commit(s), bad commit known
➜  my-app git:(main|BISECTING) git bisect good 280b51e2
Bisecting: 7 revisions left to test after this (roughly 3 steps)
[acddd382bd8b469121ac783f49854595707c3417] Fix typo in footer

➜  my-app git:((acddd382...)|BISECTING) git bisect good
Bisecting: 3 revisions left to test after this (roughly 2 steps)
[3bd60eb13c196d7c2255ed6dd61d70b5de7150ac] Add payment webhooks
```

Dans mon exemple, l'application fonctionnait au commit `acddd382` : j'ai répondu `git bisect good`, et `git bisect` est passé au milieu des commits plus récents (`3bd60eb1`).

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

## Lire le résultat et sortir avec `git bisect reset`

Répétez jusqu'à ce qu'il ne reste plus aucune révision.

```zsh
➜  my-app git:(main) git bisect start
status: waiting for both good and bad commits
➜  my-app git:(main|BISECTING) git bisect bad
status: waiting for good commit(s), bad commit known
➜  my-app git:(main|BISECTING) git bisect good 280b51e2
Bisecting: 7 revisions left to test after this (roughly 3 steps)
[acddd382bd8b469121ac783f49854595707c3417] Fix typo in footer

➜  my-app git:((acddd382...)|BISECTING) git bisect good
Bisecting: 3 revisions left to test after this (roughly 2 steps)
[3bd60eb13c196d7c2255ed6dd61d70b5de7150ac] Add payment webhooks

➜  my-app git:((3bd60eb1...)|BISECTING) git bisect bad
Bisecting: 1 revision left to test after this (roughly 1 step)
[ce467828e5c6a90c2c5510abab17061798d2d3af] Add payment form

➜  my-app git:((ce467828...)|BISECTING) git bisect good
Bisecting: 0 revisions left to test after this (roughly 0 steps)
[e7b6947b7178a1d06cc3aa6c193101a755404a1a] Change CORS

➜  my-app git:((e7b6947b...)|BISECTING) git bisect bad
e7b6947b7178a1d06cc3aa6c193101a755404a1a is the first bad commit
commit e7b6947b7178a1d06cc3aa6c193101a755404a1a
Author: Remi Mercier <remi@example.com>
Date:   Tue Aug 3 13:51:20 2021 +0000

    Change CORS
```

`git bisect` affiche le premier commit fautif : ici, `e7b6947b`, « Change CORS ».

Une fois le premier commit fautif trouvé, lancez `git bisect reset` pour sortir du mode `bisect` et revenir sur la branche où vous étiez avant `git bisect start` (ici, `main`) :

```zsh
➜  my-app git:((e7b6947b...)|BISECTING) git bisect reset
Previous HEAD position was e7b6947 Change CORS
Switched to branch 'main'
```

Petite parenthèse : si vous devez essayer votre application à la main, c'est sans doute qu'il vous manque un test quelque part. Dans mon cas, le problème aurait demandé un test d'intégration et des _mocks_ pour simuler les réponses entre deux services.

Bref, `git bisect`, c'est tellement plus rapide que de chercher à l'aveugle !

## Et si je ne peux pas tester un commit ?

Si vous ne pouvez pas essayer le commit que `git bisect` vous propose, utilisez `git bisect skip` : `git bisect` choisira un autre commit à proximité.

## Automatiser avec `git bisect run`

Plus haut, je disais que si vous testez votre application à la main, il vous manque sans doute un test. Si ce test existe, `git bisect` peut l'exécuter à chaque étape à votre place :

```zsh
➜  my-app git:(main) git bisect start HEAD 280b51e2
➜  my-app git:((acddd382...)|BISECTING) git bisect run bundle exec rspec spec/requests/payments_spec.rb
running 'bundle' 'exec' 'rspec' 'spec/requests/payments_spec.rb'
...
e7b6947b7178a1d06cc3aa6c193101a755404a1a is the first bad commit
...
bisect found first bad commit
```

`git bisect start <bad> <good>` remplace les trois premières commandes. Ensuite, `git bisect run` lance votre commande sur chaque commit proposé : si elle réussit (code de sortie `0`), le commit est « good » ; si elle échoue, il est « bad ». Le code de sortie `125` dit à `git bisect` de passer le commit, comme `skip`.

Attention : si votre test n'existait pas encore dans les anciens commits, copiez-le hors du dépôt et lancez cette copie.

Vous vous êtes trompé·e de réponse en cours de route ? Enregistrez vos réponses avec `git bisect log > bisect.log`, supprimez la ligne fautive et celles d'après dans le fichier, puis lancez `git bisect reset` et `git bisect replay bisect.log` pour reprendre à partir de là.

## Récapitulatif des commandes git bisect

| Commande | Ce qu'elle fait |
| --- | --- |
| `git bisect start` | Entre dans le mode `bisect`. |
| `git bisect start <bad> <good>` | Entre dans le mode `bisect` et donne l'intervalle d'un coup. |
| `git bisect bad` | Le commit actuel ne fonctionne pas : la recherche continue dans les commits plus anciens. |
| `git bisect good <commit sha>` | Ce commit fonctionne (sans sha : le commit actuel) : la recherche continue dans les commits plus récents. |
| `git bisect skip` | Impossible de tester le commit actuel : `git bisect` en choisit un autre à proximité. |
| `git bisect run <commande>` | Lance votre commande sur chaque commit et répond « good » ou « bad » à votre place. |
| `git bisect log` / `git bisect replay <fichier>` | Enregistre vos réponses, puis les rejoue pour corriger une erreur. |
| `git bisect reset` | Sort du mode `bisect` et revient sur votre branche. |

Envie d'aller plus loin ? Jetez un œil à la documentation officielle de [git bisect](https://git-scm.com/docs/git-bisect){:target="\_blank"}.

À bientôt,

Rémi - [@remi@ruby.social](https://ruby.social/@remi)

[^1]: Une recherche linéaire est en `O(n)` : 10 fois plus de commits, 10 fois plus de temps. Une recherche dichotomique est en `O(log n)` : chaque étape coupe la liste en deux, donc doubler le nombre de commits n'ajoute qu'une étape.
