# BitHub is no longer functional

As of [September 4th 2017](https://github.com/WhisperSystems/Signal-Android/commit/258910504cc2fcc57b8868cb0ea210b21086d314), BitHub is no longer supported and will not give out rewards anymore. The documentation here is preserved in the unlikely event that BitHub is resurrected.

# About BitHub Rewards (deprecated)

## TL;DR
##### Want Bitcoins for your contribution?
Great! You don't have to apply for it. It's opt-out!

##### Don't want BTC? Just in for the glory?
Cool! Just add the word `FREEBIE` somewhere in your **Git commit message.** (Note that Git commit message is not the same as GitHub's pull request description).

## What is BitHub?
_Quoting the [BitHub repository](https://github.com/WhisperSystems/BitHub)_
>
> BitHub is a service that will automatically pay a percentage of Bitcoin funds for every submission to a GitHub repository.
>
> More information can be found in our [announcement blog post](https://whispersystems.org/blog/bithub).

## Getting paid for your contributions
On top of the glory, fame and good vibes that you get from contributing to open source projects, Open Whisper Systems repositories reward contributors also with Bitcoins. In practice this means the following:

1. You make sure you have a valid email address as your [`user.email`](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup#Your-Identity) setting in Git
1. You code
1. You submit a pull request
1. Your contribution gets merged
1. You receive a BitHub reward to your email

You don't need to put your Bitcoin address to your commits. The rewards are handled by Coinbase. You will get an email from them to **your Git commit email address**. The email contains all the necessary details on how to claim your Bitcoins.

Let's see an example. Here's a merged imaginary commit:
```
commit 91ab895dcc7f0b3f1058a909192730f7a69359f9
Author: Aristotle <primе@mov.еr>
Date:   Thu May 7 05:47:01 -352 +0200

    Move characters back and forth
```
In this case, the BitHub reward would be sent to the address `primе@mov.еr`

Because the reward is handled via email, please make sure that you have a working email address in your Git settings (try `git config user.email` to see your current address).
If a BitHub reward email has already been sent to you and you didn't have a working email address in that specific commit, then consider the reward gone for good :crying_cat_face: :money_with_wings:

## How do I know if my contribution is eligible for the BitHub reward?
If you have submitted a pull request, you already are eligible. BitHub rewards are opt-out. You don't have to ask or apply for them. Just make a contribution, open a pull request and when it has been merged you will receive it automatically to your Git commit email address.

## I want to help for free!
Awww... sweet! You can opt-out of the BitHub reward by adding the word `FREEBIE` in your Git commit message. Usually people add it to the last line as `// FREEBIE`.

Please note that the Git commit message is different from GitHub's pull request description. You don't have to write anything about the reward to the PR description. The PR description does have a template checklist which will remind you of the BitHub reward, but it's just to remind you to make the choice of opting in or out. In the end, the BitHub bot only looks for the merged commit message for the magic word `FREEBIE` – nothing else matters.

Here's an example of what a free contribution commit message might look like:
```
fucking missing comma

Fixes #3127
Closes #3131

// FREEBIE
```

### Automatically add `FREEBIE` to all commit messages
Are you bored of writing `FREEBIE` every time you commit? Do you constantly forget to add it at the bottom of your commit messages? Don't worry, you can automate it by creating a template Git commit message for the Open Whisper System projects.

For example, create a file in your home directory `~/.git_commit_template_ows_repos.txt` with the content:
```
// FREEBIE
```

Then `cd` to your repository and tell Git where your template file is:
```
cd Signal-Android
git config commit.template ~/.git_commit_template_ows_repos.txt
```

Now all your commit messages will have `// FREEBIE` by default.

## How much is the reward?
It depends on the size of the pot.
The current reward for a contribution is:

![Current BitHub Price](https://bithub.herokuapp.com/v1/status/payment/commit/)

## I want to donate to the BitHub pot!
Thanks! You can do so by clicking this magnificent banner:

[![Donate](https://cloud.githubusercontent.com/assets/3121306/11278543/d46e03d0-8eeb-11e5-9691-0da1bf643192.png)](https://www.coinbase.com/checkouts/51dac699e660a4d773216b5ad94d6a0b)

## All this is great! Are all kinds of commits really rewarded?
**(Note! This is not the official stance of Open Whisper Systems)**

Yes, but please consider if it's polite to ask for a reward for fixing a simple typo, updating docs or doing something similarly trivial. The whole community donates to the BitHub reward pot, and perhaps the people who donated didn't envision that someone would be rewarded for fixing typos.

On the other hand please don't belittle your work. You don't have to shed blood, sweat and tears for your contribution to get rewarded, so don't feel bad about opting for a reward. Even a single line change can be a result of lots of trial and error and thus valuable. Minimal changes don't always denote triviality.

----------

## References:
1) Original announcement for BitHub: https://whispersystems.org/blog/bithub/