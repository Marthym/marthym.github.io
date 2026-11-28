---
title: Votre agent IA ne devrait pas pouvoir faire planter votre PC
date: 2026-11-28
summary: |
    Codex CLI sature votre RAM et fait planter votre PC ? Limitez les ressources de vos agents IA sous Linux avec systemd et cgroups v2, sans Docker.
categories: [linux, development]
tags: [ia, codex, systemd, linux]
image: featured-ia-agents-dont-freeze-your-pc-fr.webp
toc: true
comment: /s/24yu53/la_dette_technique_cest_oqee
# alias:
#   - /2021/server-sent-event-vs-websocket-avec-spring-webflux/
---

Codex CLI, Claude Code et les agents IA de code peuvent rapidement saturer la RAM et le CPU de votre ordinateur, jusqu'à provoquer un freeze complet du système. À travers un retour d'expérience sous Linux, découvrez comment limiter efficacement leur consommation avec `systemd` et les `cgroups v2`, en incluant les processus enfants et les serveurs MCP. Une solution native, indépendante du modèle, sans Docker, sans instructions supplémentaires et sans surcoût direct en tokens.

<!--more-->

## Quand l'IA prend un peu la confiance

C'est la première fois que je parle d'IA ici. En tant que développeur de carrière, j'ai toujours eu un peu de mal à accepter l'IA. Mais force est de constater que depuis un an, les progrès faits par les agents de code s'imposent face au développement manuel. Bref... j'utilise l'IA, et Codex en particulier, en direct sur ma machine (perso, je précise), pas dans un conteneur Docker ou autre jail.

Je m'en sers comme tout le monde pour développer des outils et des applications de toutes sortes, et en ce moment pour faire le site d'e-commerce de la société d'un ami.

Le site est en full JavaScript avec un serveur Node.js, du SSR et toute l'usine. C'est top de cadrer les tâches pour Codex qui les enchaîne à un rythme effréné. Le truc avance à fond. J'ai fait plus en 3 mois que je n'aurais fait en un an. La dernière fonctionnalité en date est le scrolling continu sur les listes d'articles. Codex, dans son immense professionnalisme, a testé ce qui se passerait si un utilisateur allait à la page 1000 directement, avant d'avoir implémenté le VirtualScroll.

Le PC se met en PLS. Tout freeze, impossible de tuer le moindre processus. Obligé de redémarrer pour reprendre la main.

Cette aventure s'est reproduite la semaine suivante avec une autre fonctionnalité. J'ai alors commencé à chercher un moyen de protéger mon système de ces dérives.

## Comment on en arrive là

Codex modifie le code, lance les tests et ouvre le navigateur avec mes permissions. Pour vérifier le scrolling continu, il a essayé d'afficher 10 000 produits d'un coup. Ajoutez les builds, les serveurs MCP et les sous-agents qui lancent leurs propres processus, et tout ce petit monde peut vite mettre le PC à genoux.

### Et le bac à sable alors ?

Les agents opèrent normalement dans une sandbox, une zone dans laquelle ils sont un minimum contraint pour éviter les gros dérapages. La sandbox limite les actions, les commandes et les lectures/écritures de données en dehors du répertoire de lancement de l'agent.

Dans les faits, les agents ne font que peu de cas de la sandbox. La consigne que vous donnez à l'agent et la quantité de skills et de fichiers `AGENTS.md` font qu'il finit toujours par trouver une « interprétation » d'une consigne qui l'autorise à sortir de sa sandbox. En plus de ça, la sandbox ne limite pas les agents dans leur usage des ressources, et même si les agents se contraignaient strictement à la sandbox, **cela ne limiterait pas le problème de freeze**.

## La skill de tous les espoirs

Après le deuxième freeze et le redémarrage de mon PC, j'ai donc commencé à chercher une solution à ce problème de ressources. Et en bon utilisateur d'IA que je suis, j'ai demandé à ChatGPT s'il n'y avait pas moyen de limiter l'usage des ressources par l'agent. Je pense que je n'ai pas été très bon sur le prompt et, quand il m'a proposé une skill pour expliquer aux agents de ne pas éclater mon système, j'ai dit « super ».

Avec Codex, j'ai créé une skill, `resource-guard`, qui lui demande de passer par un script pour lancer les tests et les sous-processus. Le script limite les ressources des commandes qu'il lance.

Une petite modif du fichier `AGENTS.md` pour lui donner la consigne de toujours utiliser `resource-guard` pour lancer les tests, et voilà.

Codex passe bien par le script, et Netflix ne freeze plus quand il lance les tests. 

Au bout d'une semaine, j'ai quand même l'impression de consommer plus de tokens. Difficile de dire si la skill y est pour quelque chose, mais dans le doute, j'ai commencé à creuser ce que fait le script. J'ai fini par ouvrir le script.

> Là, vous vous dites « Roh, le nul, il a même pas regardé ce que l'IA lui a généré ! »
> Ben ouais, la flemme et l'assistanat, ça arrive vite. Après, je choisis mes batailles aussi et, sur ce coup, je n'avais pas de temps à perdre.

Sous le capot, il utilisait déjà `systemd` et les `cgroups v2`.

## Systemd et cgroups v2 : utiliser les mécanismes natifs de Linux

Systemd est le gestionnaire de système et de services utilisé par la majorité des distributions Linux modernes. Au-delà du démarrage du système, il permet de superviser les processus et de contrôler les ressources qui leur sont allouées. Pour cela, il s'appuie notamment sur les [cgroups v2 (Control Groups)](https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html?utm_source=chatgpt.com), un mécanisme natif du noyau Linux permettant de regrouper des processus et de limiter leur consommation de mémoire, de CPU ou encore leurs accès disque.

{{< figimg src="systemd-slice-scope.svg" alt="Systemd Scope and Slice" >}}

Pour organiser et contrôler ces groupes de processus, systemd introduit la notion de [slice](https://www.freedesktop.org/software/systemd/man/latest/systemd.slice.html?utm_source=chatgpt.com). Une slice permet de regrouper plusieurs unités systemd au sein d'un même cgroup et de leur attribuer un budget de ressources commun, dont les limites s'appliquent de manière cumulative.

En voilà une fonctionnalité du kernel qui semble particulièrement adaptée à ma problématique.

## Limiter les ressources de l'agent via une slice cgroups v2

On va commencer par créer une slice pour y ranger Codex. Dans `~/.config/systemd/user/codex.slice` :

```ini
[Unit]
Description=Codex Resource Guard

[Slice]
CPUAccounting=yes
CPUQuota=200%
CPUWeight=25

MemoryAccounting=yes
MemoryHigh=2G
MemoryMax=3G
MemorySwapMax=256M

TasksAccounting=yes
TasksMax=256

IOAccounting=yes
IOWeight=25
```

On va ensuite activer la slice :

```shell
systemctl --user daemon-reload
systemctl --user start codex.slice
```

Puis pour vérifier l'état de la slice :

```shell
systemctl --user status codex.slice
```

Enfin, pour lancer Codex dans la slice :

```shell
systemd-run --user --scope --slice=codex.slice codex
```

Cette dernière commande est un peu longue et on n'a pas envie de s'en souvenir. On va se rajouter un alias shell pour pouvoir utiliser directement `codex`. Via cet alias, les systèmes qui lancent la commande en tâche de fond utiliseront aussi la slice pour lancer Codex.

Dans `~/.bash_aliases` ou dans `~/.config/fish/aliases.fish` si vous avez la bonne idée d'être sous `fish` :

```shell
alias codex='systemd-run --user --scope --slice=codex.slice codex'
```

### Redémarrage de Codex

Il faudra ensuite redémarrer Codex. Attention, il ne suffit pas de relancer le client. Il y a un serveur qui tourne en arrière-plan et il est important de le stopper aussi :

```shell
codex app-server daemon stop
```

Ensuite, vous pouvez relancer votre CLI comme d'habitude. Il va se charger de redémarrer le serveur et, comme vous avez positionné un alias, il va le faire dans la slice. Attention à bien vérifier ça, sinon votre configuration sera juste inutile.

```shell
❯ systemd-cgls --user-unit=codex.slice --full --no-pager
Unit codex.slice (/user.slice/user-1000.slice/user@1000.service/codex.slice):
└─run-p1165422-i1165722.scope
  ├─1165468 /home/marthym/.codex/packages/app-server-daemon/releases/0.172.0-x86_64-unknown-linux-musl/bin/codex app-server --listen unix:// --analytics-default-enabled --managed-daemon
  └─1168704 /home/marthym/.codex/packages/app-server-daemon/releases/0.172.0-x86_64-unknown-linux-musl/bin/codex-code-mode-host --listen grpc+stdio://
```

Vous devriez voir quelque chose comme ça après lancement.

## Les limites de cette approche

Cette approche a le mérite de régler le problème de freeze intempestif. Attention cependant, il ne s'agit pas d'une mesure de sécurité. L'agent n'est pas enfermé dans un environnement cloisonné. Il ne s'agit que d'un contrôle sur la quantité de ressources qu'il utilise, pas sur la nature de ces ressources.

Il existe d'autres approches plus restrictives et sécuritaires, comme enfermer l'agent dans un conteneur Docker, voire dans une VM.

Cette approche vient aussi avec quelques contraintes. Selon les restrictions que vous appliquez à la slice, les processus de l'agent risquent d'être arrêtés faute de mémoire, ce qui peut augmenter la consommation de tokens si l'agent doit réexécuter en boucle les tâches interrompues. À surveiller donc.

## Conclusion

Je laisse désormais `systemd` imposer les limites de ressources. Sur une machine Linux qui utilise `systemd`, je peux reprendre le même principe pour Claude Code ou Gemini.
