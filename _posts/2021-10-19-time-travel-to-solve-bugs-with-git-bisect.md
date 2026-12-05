---
layout: post
title: "Introduction to Git Bisect: travel through time and bugs"
date: 2021-10-20
last_modified_at: 2026-12-05
tags: [debugging]
permalink: /how-to-use-git-bisect/
translation_key: how-to-use-git-bisect
excerpt: "No matter how thorough your test coverage is, you can't test everything. So when you introduce a bug in your application, git bisect will help you zero in on your regression's origin."
favorite: true
---

> ## TL;DR: How do I find the commit that introduced a bug with git bisect?
>
> `git bisect` is a great tool to find the commit that introduced a bug in your application. **It runs a binary search through your commits: instead of checking them one by one, it jumps to the middle of a range and halves it at each step.** In my example, I start from a broken `main` and a commit I know worked, and `git bisect` leads me to the first bad commit in a few steps.
>
> - **Give it a range**: `git bisect start`, then `git bisect bad` for the current HEAD, which doesn't work, and `git bisect good <commit sha>` for the last known working commit.
> - **Actually test your app at each step**, then answer `git bisect good` or `git bisect bad`. Don't answer based on your assumptions: you'll end up at the commit you already suspected. Use `git bisect skip` if you can't test a commit, or let `git bisect run` run a test for you.
> - **Run `git bisect reset` once you've found the first bad commit** to go back to your branch.
{:.tldr}

No matter how thorough your [test coverage](/topics/testing/) is, you can't test everything.

One day, you'll introduce a regression in your application, and you won't notice it straight away. When you finally realize you broke your feature, it can be hard to pinpoint where and when it happened. It's even harder when several people are working on the same application.

Now is a good time to get acquainted with __`git bisect`__, a Git command that uses binary search to find the commit that introduced a bug.

Ready to time travel through your application?

## The inefficient way of debugging: checking every commit, one by one

The other day, the situation described above happened to me.

My first instinct was to browse the list of commits and check each one for breaking changes. I kept throwing wild guesses for an hour before giving up.

Going through your commits one by one, from newest to oldest, is a _linear_ search: the time it takes grows at the same rate as the number of commits.

It might work if you have a couple of commits. But with 1,000 commits to check, you might need up to 1,000 tries.

On the other hand, `git bisect` uses a binary search algorithm to search through your list of commits. And it's fast: for 1,000 commits, about ten steps are enough[^1].

Ok, but what is a binary search?

A binary search takes a sorted list of information. Instead of checking elements one by one, from first to last, the algorithm jumps straight to the middle element.

Based on the condition of your search, the algorithm will either:
- return the current element
- inspect the left-hand side of your list
- inspect the right-hand side of your list

At each iteration, the algorithm checks the middle element in an ever-narrowing list.

TL;DR: A binary search doesn't check every element in the list. Only a fraction of them.

`git bisect` works in a similar way. Your commit history is "sorted" too: every commit before the faulty one is good, every commit after it is bad.

## The efficient way of debugging: `git bisect`

Right now, your application doesn't work as intended. But you _do_ know that two months ago, your application was working fine. Somewhere in your list of commits, you introduced a regression.

The problem? You don't know when.

There is one commit that draws a line in your application's timeline:
- before that faulty commit, your application worked fine
- after that faulty commit, your application crashes

`git bisect` leverages binary search to pinpoint the commit that introduced the regression.

It uses the most recent "bad" commit and the last know "good" commits as a range.

`git bisect` picks a commit in the middle of that range and asks you whether the selected commit is "good" or "bad". It continues narrowing down the range until it finds the exact commit that introduced the change.

## Getting started: `git bisect start`, `bad`, and `good`

Let's try it:

```
➜  my-app git:(main) git bisect start
status: waiting for both good and bad commits
➜  my-app git:(main|BISECTING) git bisect bad
status: waiting for good commit(s), bad commit known
➜  my-app git:(main|BISECTING) git bisect good 280b51e2
Bisecting: 7 revisions left to test after this (roughly 3 steps)
[acddd382bd8b469121ac783f49854595707c3417] Fix typo in footer
```
Here's a breakdown:
- `git bisect start` lets you enter the `bisect` mode.
- `git bisect bad`: tells `bisect` that the current HEAD doesn't work.
- `git bisect good 280b51e2`: tells `bisect` the last known working commit.
- `Bisecting: 7 revisions left...`: the number of commits left to test, and an estimate of the remaining steps.
- `[acddd382...] Fix typo...`: the commit your app is currently staged.

Instead of checking commits one by one, `git bisect` jumps to the middle commit in your list (here, the commit `acddd382bd8b469121ac783f49854595707c3417`) and __stage your application in the state it was at that time__. Fancy!

## Test each commit git bisect picks

You can now interact with your application. Run your tests. Go and try the faulty feature in your local environment. I repeat, go and check your app. Click on something!

Why am I insisting on this? Because the first time I used `bisect`, I had a preconception about the commit that had introduced the bug. Instead of testing my application at each stage of the process, I told `git bisect` what I imagined the state was. I ended up in a self-referential loop that led me to the commit I assumed in the first place.

Once I started using `git bisect` correctly, I realized I was quite wrong about the breaking commit.

## How `git bisect` narrows down the range

Back to our current `bisect`.

```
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

In my example, the app worked at commit `acddd382`: I answered `git bisect good`, and `git bisect` jumped to the middle of the newer commits (`3bd60eb1`).

If this current state is faulty, it means the bug was introduced earlier. When typing `git bisect bad`, `git bisect` takes a note about the non-working state of your application then jumps to the middle commit on the left-hand side of our range (i.e. older commits).

<img src="/assets/media/2021/10/remi-mercier-how-to-use-git-bisect-02.jpg" alt="a graph about git bisect bad commit">

If the application works fine in the current state, `git bisect good` will prompt` git bisect` to explore the right-hand side of our range (i.e. newer commits).

<img src="/assets/media/2021/10/remi-mercier-how-to-use-git-bisect-01.jpg" alt="a graph about git bisect good commit">

## Read the result and exit with `git bisect reset`

Repeat until there are no revisions left.

```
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

`git bisect` shows the first bad commit: here, `e7b6947b`, "Change CORS".

Once `git bisect` has found the first bad commit, run `git bisect reset` to exit bisect mode and go back to the branch you were on before `git bisect start` (here, `main`):

```
➜  my-app git:((e7b6947b...)|BISECTING) git bisect reset
Previous HEAD position was e7b6947 Change CORS
Switched to branch 'main'
```

An aside: if you need to try your app in real life, it probably means you need to write a test of some kind. In my case, the problem would have required an integration test and mocking responses between two services.

It's just so much faster than looking for things in the dark!

## What if I can't test a commit?

If you can't try the commit `git bisect` currently outputs, you can use `git bisect skip`, and `git bisect` will pick another commit nearby.

## Automate it with `git bisect run`

Earlier, I said that if you need to try your app by hand, you probably need a test. If that test exists, `git bisect` can run it at each step for you:

```
➜  my-app git:(main) git bisect start HEAD 280b51e2
➜  my-app git:((acddd382...)|BISECTING) git bisect run bundle exec rspec spec/requests/payments_spec.rb
running 'bundle' 'exec' 'rspec' 'spec/requests/payments_spec.rb'
...
e7b6947b7178a1d06cc3aa6c193101a755404a1a is the first bad commit
...
bisect found first bad commit
```

`git bisect start <bad> <good>` replaces the first three commands. Then, `git bisect run` runs your command on each commit it picks: if it succeeds (exit code `0`), the commit is "good"; if it fails, it's "bad". Exit code `125` tells `git bisect` to skip the commit, like `skip`.

Careful: if your test didn't exist yet in older commits, copy it outside the repository and run that copy.

Made a wrong call along the way? Save your answers with `git bisect log > bisect.log`, delete the wrong line and everything after it in the file, then run `git bisect reset` and `git bisect replay bisect.log` to pick up from there.

## git bisect cheat sheet

| Command | What it does |
| --- | --- |
| `git bisect start` | Enters `bisect` mode. |
| `git bisect start <bad> <good>` | Enters `bisect` mode and sets the range in one go. |
| `git bisect bad` | The current commit doesn't work: the search continues in older commits. |
| `git bisect good <commit sha>` | This commit works (no sha: the current commit): the search continues in newer commits. |
| `git bisect skip` | You can't test the current commit: `git bisect` picks another one nearby. |
| `git bisect run <command>` | Runs your command on each commit and answers "good" or "bad" for you. |
| `git bisect log` / `git bisect replay <file>` | Saves your answers, then replays them to fix a wrong call. |
| `git bisect reset` | Exits `bisect` mode and goes back to your branch. |

Feeling adventurous? You can check the official documentation for [git bisect](https://git-scm.com/docs/git-bisect){:target="\_blank"}.

Cheers,

Rémi - [@remi@ruby.social](https://ruby.social/@remi)

[^1]: A linear search is `O(n)`: 10x the commits, 10x the time. A binary search is `O(log n)`: each step halves the list, so doubling the number of commits only adds one step.
