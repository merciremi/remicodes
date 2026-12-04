---
layout: post
title: "Débuter avec RSpec : la syntaxe de base"
date: 2026-12-04
excerpt: "Dans ce deuxième volet de mon introduction à RSpec, je me concentre sur la syntaxe. Voici un glossaire des mots-clés que vous utiliserez le plus souvent pour tester avec RSpec : describe, subject, let et let!, it, context, etc."
lang: fr
tags: [testing]
permalink: /fr/debuter-avec-rspec-la-syntaxe/
translation_key: rspec-fundamentals-glossary
translation_service: "Opus 5.5"
translation_date: 2026-12-04
---

> ## TL;DR : C'est quoi la syntaxe de base de RSpec ?
>
> **La syntaxe de RSpec tient en une poignée de méthodes qui construisent un test lisible, de ce que vous testez à ce que vous attendez.** Dans mon exemple, je teste la méthode d'instance `#full_name` d'un modèle `User` : elle doit renvoyer `"Buffy Summers"`, et lever une erreur quand l'utilisateur n'a pas de nom de famille.
>
> - **`describe` regroupe vos tests autour de _quelque chose_** (une classe, une méthode), tandis que **`context` les regroupe autour d'une situation** (un nom de famille manquant, une valeur `nil`).
> - **`subject` indique à RSpec ce qu'il doit évaluer** (`subject { user.full_name }`), et **`let` crée des variables _lazy_ et mémoïsées** : évaluées la première fois qu'un test les appelle, puis mises en cache jusqu'à la fin de l'exemple. `let!` est évalué avant chaque test.
> - **`it` décrit le comportement attendu, et `expect` le vérifie avec un _matcher_** : `expect(subject).to eq("Buffy Summers")`, ou `expect { subject }.to raise_error(...)` pour les erreurs.
{:.tldr}

Dans ce deuxième volet de mon [introduction à RSpec](/topics/rspec/), je vous présente les méthodes que vous utiliserez le plus souvent pour tester avec RSpec : `describe`, `subject`, `let` et `let!`, `context` et `it`.

Si vous n'avez pas lu le premier volet – [comment installer RSpec, nommer vos fichiers et comprendre leur structure](/fr/rspec-tutoriel-debutant-installation/) –, allez-y, je vous attends.

C'est bon ? Passons à la suite !

Nous allons écrire un test pour un modèle `User`. J'expliquerai les concepts et les mots-clés au fur et à mesure.

## Décrire votre abstraction avec `describe`

Nous avons déjà exploré le fonctionnement de `describe` dans le premier article. Alors, voici un résumé de ce qu'est `describe` dans RSpec :

> `describe` est une méthode qui sert à regrouper vos tests autour d'une abstraction commune : une classe, une requête, etc. C'est une sorte d'enveloppe qui regroupe un groupe de tests.

Comme les méthodes sont aussi des abstractions, vous imbriquerez souvent plusieurs `describe` dans votre groupe de tests. 

Testons une méthode d'instance : `#full_name`.

```ruby
  # spec/models/user_spec.rb

  require 'rails_helper'

  RSpec.describe User, type: :model do
    describe '#full_name' do
      # test the output of the method full_name
    end
  end
```

Comme vous pouvez le voir, le premier `describe` est appelé sur le module `RSpec` et décrit la classe `User`. <mark>C'est le groupe de tests de plus haut niveau</mark>. Le second `describe` est appelé à l'intérieur de ce groupe de tests et décrit la méthode d'instance `#full_name`.

Le second `describe` est imbriqué dans le premier. Tous les deux décrivent _quelque chose_ : une classe, une méthode.

J'insiste sur ce _« quelque chose »_. Nous y reviendrons quand nous parlerons de `context`.

Remarquez que le second `describe` prend une chaîne de caractères en argument. Cette chaîne décrit l'abstraction que vous testez. En règle générale, quand vous testez une méthode, mettez le nom de la méthode en description. Préfixez-la d'un dièse ou d'un point, selon la portée de la méthode :
- `describe '#instance_method_name'` pour les méthodes d'instance
- `describe '.class_method_name'` pour les méthodes de classe

Quand vous lancez vos tests, RSpec affiche votre description comme ceci :

```zsh
  Randomized with seed 4321

  User
    #full_name
```


Une fois nos tests écrits, RSpec affichera plus de détails.

## Déclarer votre abstraction avec `subject` (et le _named subject_)

**`subject` est une méthode RSpec qui déclare l'abstraction que vous testez.** Ce peut être une méthode, une requête, un objet sérialisé, etc. Dans notre exemple, c'est la méthode `#full_name`.

```ruby
  # spec/models/user_spec.rb

  require 'rails_helper'

  RSpec.describe User, type: :model do
    describe '#full_name' do
      subject { user.full_name }
    end
  end
```

`subject` est une méthode qui prend un bloc, dans lequel j'appelle la méthode `#full_name` sur une instance de `User`.

Quelle différence entre `subject` et `describe`, alors ? `subject` indique à RSpec ce qu'il doit évaluer. `describe` est uniquement là pour rendre vos tests lisibles.

Parfois, vous aurez besoin de faire explicitement référence à votre `subject` dans vos tests (nous verrons un exemple dans un instant). Dans ce cas, mieux vaut lui donner un nom.

```ruby
  # spec/models/user_spec.rb

  require 'rails_helper'

  RSpec.describe User, type: :model do
    describe '#full_name' do
      subject(:full_name_method) { user.full_name }
    end
  end
```


Ici, `full_name_method` fera référence au résultat de la méthode `#full_name` dans nos tests. J'ai choisi un nom un peu pourri – `full_name_method` – pour bien distinguer le nom du `subject` de l'évaluation de la méthode elle-même.

Pourquoi la classe `User` n'est-elle pas le `subject` de tout notre groupe de tests ? On teste bien le modèle `User`, non ? Vous avez raison. Nous testons  bien la classe `User`, mais vous ne pouvez pas tester une classe d'un seul bloc. Vous testez chaque partie, chaque comportement, jusqu'à couvrir toute votre classe. Chaque partie est un `subject` différent, composé de comportements différents. C'est pour cette raison que RSpec se présente comme un outil de _behavior driven development_.

Mais attendez. Dans notre exemple, d'où sort ce `user.full_name` ? Je vais vous montrer comment fonctionnent les variables dans RSpec.

## Créer des variables avec `let` et `let!`

**`let` est une méthode RSpec qui crée des variables _lazy_ et mémoïsées pour vos tests.**

```ruby
  # spec/models/user_spec.rb

  require 'rails_helper'

  RSpec.describe User, type: :model do
    let(:user) { User.create(first_name: 'Buffy', last_name: 'Summers') }

    describe '#full_name' do
      subject { user.full_name }
    end
  end
```


Ici, nous créons un utilisateur et nous l'assignons à la variable `user`.

Mais pourquoi ne pas écrire un bon vieux `user = User.create` ? On se débarrasserait de ces `:` et de ces `{}` !

Techniquement, c'est possible. C'est du code valide, et vos tests pourront accéder à la valeur stockée dans `user`.

Mais `let` ne sert pas seulement à assigner des valeurs à des variables.

D'abord, l'évaluation de `let` est _lazy_. Dans notre exemple, l'utilisateur ne sera créé et assigné qu'au moment où vos tests appelleront la variable `user` pour la première fois. Ensuite, `let` est une méthode mémoïsée. Une fois évaluée, sa valeur est mise en cache jusqu'à la fin de l'exemple : si vous appelez `user` deux fois dans le même test, `User.create` ne s'exécute qu'une fois. En revanche, le cache ne passe pas d'un exemple à l'autre. Dans l'exemple ci-dessus, `let(:user)` est défini dans le groupe de tests de plus haut niveau (le bloc `RSpec.describe`)[^1] : tous les exemples peuvent donc appeler `user`, et chacun obtient son propre utilisateur.

### Quelle différence entre `let` et `let!` ?

Si vous voulez forcer l'évaluation de `User.create` avant l'exécution de vos tests, utilisez plutôt `let!`. C'est pratique quand vous devez créer plusieurs instances pour "planter le décor" de vos tests.

Pour résumer :
- `let(:user) { ... }` n'est évalué que la première fois qu'un test appelle la variable `user`.
- `let!(:user) { ... }` est évalué avant chaque test.

Et voici comment `let` et `let!` se comparent aux autres façons de préparer vos tests :

| | Quand est-ce évalué ? | Valeur réutilisable dans l'exemple ? | Usage typique |
|---|---|---|---|
| `let` | Au premier appel dans l'exemple | Oui, mise en cache jusqu'à la fin de l'exemple | Le cas par défaut |
| `let!` | Avant chaque exemple | Oui, mise en cache jusqu'à la fin de l'exemple | Créer des données qui doivent exister avant le test (en base, par exemple) |
| `before` | Avant chaque exemple | Seulement via des variables d'instance (`@user`) | Les actions sans valeur à nommer (connecter un utilisateur, configurer un _mock_) |
| Variable locale (`user = ...`) | Une seule fois, au chargement du fichier | Oui, mais partagée entre tous les exemples | À éviter : le _state_ fuit d'un test à l'autre |

### Quelle différence entre `subject` et `let` ?

`subject` et `let` sont tous les deux _lazy_ et mémoïsés : ils ne sont évalués qu'au premier appel, puis mis en cache jusqu'à la fin de l'exemple. Leur différence tient à leur rôle :
- `subject` désigne _ce que vous testez_. Un seul `subject` est actif pour chaque exemple, et des raccourcis comme `is_expected` (nous le verrons plus bas) s'appuient dessus.
- `let` crée les variables dont votre test a besoin. Vous pouvez en déclarer autant que nécessaire.

### Les autres variables

Dans vos tests, vous aurez aussi accès à la variable `described_class`, qui représente l'abstraction principale de votre fichier de test. Dans notre cas, c'est la classe `User`.

### Des `let` selon le contexte

Vous aurez souvent besoin de changer la valeur de vos variables selon le contexte. Voici un exemple :

```ruby
  # spec/models/user_spec.rb

  require 'rails_helper'

  RSpec.describe User, type: :model do
    let(:user) { User.create(first_name: first_name, last_name: last_name) }

    describe '#full_name' do
      subject { user.full_name }

      let(:first_name) { 'Buffy' }
      let(:last_name) { 'Summers' }
    end
  end
```


Ici, `user` est toujours accessible partout, mais `first_name: 'Buffy'` et `last_name: 'Summers'` ne sont accessibles que dans le groupe de tests de `#full_name`.

Vous pouvez ainsi changer la valeur quand vous changez de contexte. Et puisqu'on parle de contexte, voyons la méthode `context`.

## Tester les différents contextes avec `context`

**`context` est une méthode RSpec qui regroupe des tests autour d'une situation précise** (un attribut `nil`, un paramètre manquant), à l'intérieur d'un bloc `describe`. Le plus simple, c'est de vous montrer un exemple.

```ruby
  # spec/models/user_spec.rb

  require 'rails_helper'

  RSpec.describe User, type: :model do
    let(:user) { User.create(first_name: 'Buffy', last_name: 'Summers') }

    describe '#full_name' do
      subject { user.full_name }

      context 'when a user has a first_name and a last_name' do
        # test the output of the method full_name under a specific constraint
      end

      context 'when a user has no last_name' do
        let(:user) { User.create(first_name: 'Buffy', last_name: nil) }

        # test the output of the method full_name under another constraint
      end
    end
  end
```

Autrement dit :

> `context` sert à regrouper vos tests autour d'un – roulement de tambour 🥁 – contexte.

Je sais. Dit comme ça, ça a l'air bête.

Si vous attendez un résultat différent de votre méthode `#full_name` selon une condition – un nom de famille vide, par exemple –, vous pouvez regrouper vos tests dans plusieurs blocs `context`.

Quelques exemples de contextes que vous croiserez dans vos tests :
- Que se passe-t-il si un attribut vaut `nil` alors que j'attendais une valeur _truthy_ ?
- Que se passe-t-il si mon entrée n'est pas du type attendu ?
- Que se passe-t-il quand une méthode lève une erreur ? Et quand elle n'en lève pas ?

Voici ce qu'affichent vos tests avec quelques contextes :

```zsh
  Randomized with seed 4321

  User
    #full_name
      when a user has a first_name and a last_name
        ...
      when a user has no last_name
        ...

```


### Quand utiliser `describe` et quand utiliser `context` ?

Pour être honnête, quand j'ai commencé à écrire des tests, j'utilisais `describe` et `context` indifféremment. Puis, avec le temps, j'ai adopté une convention :

- Quand je teste _quelque chose_ – une classe, une méthode, une abstraction –, j'utilise `describe`.
- Quand je teste _comment ce quelque chose se comporte dans une situation donnée_ – un paramètre manquant, une valeur `nil`, etc. –, j'utilise `context`.

| | Regroupe les tests autour de... | Exemple | Formulation typique |
|---|---|---|---|
| `describe` | _Quelque chose_ : une classe, une méthode | `describe '#full_name'` | Le nom de la classe ou de la méthode |
| `context` | Une situation | `context 'when a user has no last_name'` | Commence par _when_, _with_ ou _without_ |

## Décrire votre test avec `it`

**`it` est une méthode RSpec qui définit un exemple, c'est-à-dire un test** : elle prend en argument une description du comportement attendu et un bloc qui contient l'_expectation_.

On y est presque ! Mais avant d'écrire le _vrai_ contenu de notre premier test, il faut le décrire. C'est le rôle de `it`. Comme `describe` est une enveloppe qui construit un groupe de tests, `it` est une enveloppe qui construit un exemple.

La description de chaque test doit énoncer le comportement attendu de l'abstraction que vous testez.

```ruby
  # spec/models/user_spec.rb

  require 'rails_helper'

  RSpec.describe User, type: :model do
    let(:user) { User.create(first_name: 'Buffy', last_name: 'Summers') }

    describe '#full_name' do
      subject { user.full_name }

      context 'when a user has a first_name and a last_name' do
        it "returns the user's full name" do
          # test expected behaviour
        end
      end

      context 'when a user has no last_name' do
        let(:user) { User.create(first_name: 'Buffy', last_name: nil) }

        it "returns an error" do
          # test the expected behaviour
        end
      end
    end
  end
```

Pour chaque `context`, j'attends un résultat précis. `it` explicite ce que mon abstraction doit me renvoyer.

RSpec affiche vos `it` dans la console :

```zsh
  Randomized with seed 4321

  User
    #full_name
      when a user has a first_name and a last_name
        returns the user's full name
      when a user has no last_name
        returns an error

```

Vous voyez ? C'est super facile à lire. Vous testez la méthode d'instance `full_name` définie dans votre classe `User`. Quand votre instance de `User` a un prénom et un nom de famille, vous attendez de votre méthode qu'elle renvoie le nom complet de l'utilisateur. Quand votre utilisateur n'a pas de nom de famille, vous attendez de votre méthode qu'elle lève une erreur.

Et maintenant, place au corps de notre premier test : notre _expectation_ (on pourrait le traduire par "un comportement attendu").

## Décrire le comportement attendu avec `expect`

**`expect` est une méthode RSpec qui enveloppe le résultat réel de votre code pour le comparer au résultat attendu**, à l'aide d'un _matcher_ comme `eq` ou `raise_error`.

RSpec est centré sur le comportement. Il vous permet de comparer le comportement attendu de votre abstraction avec son comportement réel (c'est-à-dire votre `subject`).

Vous attendez (`expect`) du `subject` de votre test qu'il soit égal à / contienne / inclue le résultat attendu. Je vous montre.

```ruby
  # spec/models/user_spec.rb

  require 'rails_helper'

  RSpec.describe User, type: :model do
    let(:user) { User.create(first_name: 'Buffy', last_name: 'Summers') }

    describe '#full_name' do
      subject { user.full_name }

      context 'when a user has a first_name and a last_name' do
        it "returns the user's full name" do
          expect(subject).to eq("Buffy Summers")
        end
      end

      context 'when a user has no last_name' do
        let(:user) { User.create(first_name: 'Buffy', last_name: nil) }

        it "returns an error" do
          expect { subject }.to raise_error(UserErrors::InvalidLastName)
        end
      end
    end
  end
```

`expect` prend votre `subject` en argument et renvoie un objet `ExpectationTarget` qui contient le résultat réel de l'évaluation de votre abstraction. Puis j'appelle la méthode `.to` avec un _matcher_ en argument. Dans notre exemple, `eq` et `raise_error` sont des _matchers_. Ces _matchers_ prennent eux aussi un argument : le résultat attendu.

Le rôle des _matchers_ est de comparer le résultat attendu avec le résultat réel. Voici le [code de RSpec](https://github.com/rspec/rspec-expectations/blob/main/lib/rspec/matchers/built_in/eq.rb#L34){:target="\_blank"}, c'est plutôt simple :

```ruby
  module RSpec
    module Matchers
      module BuiltIn
        class Eq < BaseMatcher
          # ...

          private

          def match(expected, actual)
            actual == expected
          end
        end
      end
    end
  end
```

Si votre attendu est satisfait, la description de votre exemple s'affiche en vert. Sinon, elle s'affiche en rouge.

### Pourquoi des accolades dans `expect { }` pour tester une erreur ?

Remarquez les accolades dans `expect { subject }.to raise_error(...)`. Pour tester une erreur, `expect` a besoin d'un bloc : RSpec doit exécuter votre code lui-même pour intercepter l'erreur. Avec `expect(subject)`, l'erreur serait levée avant que `raise_error` ait pu l'intercepter, et votre test échouerait.

Avant de conclure, passons en revue les _exprectations_ et les _matchers_ de base de RSpec.

### Les _expectations_  et les _matchers_ de base

Le rôle des _expectations_ est surtout de créer un objet `ExpectationTarget` qui répond à `.to` ou à `.to_not`. `.to` et `.to_not` vous permettent d'écrire des attentes positives ou négatives. C'est aussi là que RSpec gère certains cas particuliers, comme les _aggregate failures_ (quand vous testez plusieurs assertions dans un même exemple[^2]).

Vous pouvez écrire votre attente de trois façons :

```ruby
  # spec/models/user_spec.rb

  require 'rails_helper'

  RSpec.describe User, type: :model do
    let(:user) { User.create(first_name: 'Buffy', last_name: 'Summers') }

    describe '#full_name' do
      subject { user.full_name }

      it "returns the user's full name" do
        expect(subject).to eq("Buffy Summers")
      end

      it { expect(subject).to eq("Buffy Summers") }

      it { is_expected.to eq("Buffy Summers") }
    end
  end
```

Quand vous écrivez `it { expect(subject).to ... }`, RSpec génère lui-même la description. `is_expected` déclenche implicitement l'évaluation de votre `subject` et renvoie une description générée par RSpec.

Vous pouvez explorer les [expectations dans le code de RSpec](https://github.com/rspec/rspec-expectations/tree/main/lib/rspec/expectations){:target="\_blank"}.

Les _matchers_ sont une fonctionnalité puissante. Ils vous permettent de définir des règles de correspondance précises entre votre résultat réel et votre résultat attendu :

- `eq` fait une simple comparaison.
- `contain_exactly` vérifie que chaque argument passé à votre _matcher_ est contenu dans votre résultat réel, quel que soit l'ordre.
- `include` vérifie que l'argument passé à votre _matcher_ est inclus dans votre résultat.
- `have_http_status` est super pratique pour tester les réponses de vos requêtes. Attention, ce _matcher_ ne fait pas partie de RSpec lui-même : il est fourni par [rspec-rails](https://rspec.info/features/8-0/rspec-rails/matchers/have-http-status-matcher/){:target="\_blank"}.

Vous trouverez tous les _matchers_ fournis par RSpec [ici](https://github.com/rspec/rspec-expectations/tree/main/lib/rspec/matchers/built_in){:target="\_blank"}.

Trop la flemme de tout lire ? Je vous ai fait un gif.

<video src="/assets/media/2021/03/rspec-fundamentals-glossary-remi-mercier.mp4" width="1024" height="600" autoplay loop muted playsinline aria-label="un test qui se construit"></video>

Si vous voulez creuser, voici quelques liens :

- [How RSpec works?](https://www.youtube.com/watch?v=B8yKlTNlY5E){:target="\_blank"} : une présentation de Sam Phippen à la RubyKaigi 2019, qui donne une bonne introduction à l'architecture de RSpec. C'est top !
- [La bibliothèque principale de RSpec](https://github.com/rspec/rspec-core/tree/main/lib/rspec/core){:target="\_blank"} : elle contient `it`, `describe`, `context`.
- [Les attentes de RSpec](https://github.com/rspec/rspec-expectations){:target="\_blank"} : elles contiennent `expect` et les _matchers_.

À bientôt,

Rémi - [@remi@ruby.social](https://ruby.social/@remi)

[^1]: C'est le contexte qui englobe tous vos tests de la classe `User`.
[^2]: Les `aggregate failures` sont bien pratiques pour tester les attributs d'un objet sérialisé.
