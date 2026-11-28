---
title: Votre agent IA ne devrait pas pouvoir faire planter votre PC
date: 2026-11-28
summary: |
    Codex CLI sature votre RAM et fait planter votre PC ? Limitez les ressources de vos agents IA sous Linux avec systemd et cgroups v2, sans Docker.
categories: [management]
tags: [free, humeur, Oqee, dette, freebox]
#image: featured-la-dette-technique-c-est-oqee.webp
toc: true
comment: /s/24yu53/la_dette_technique_cest_oqee
# alias:
#   - /2021/server-sent-event-vs-websocket-avec-spring-webflux/
---

Codex CLI, Claude Code et les agents IA de code peuvent rapidement saturer la RAM et le CPU de votre ordinateur, jusqu'à provoquer un freeze complet du système. À travers un retour d'expérience sous Linux, découvrez comment limiter efficacement leurs ressources avec `systemd` et les `cgroups v2`, en incluant les processus enfants et les serveurs MCP. Une solution native, indépendante du modèle, sans Docker, sans instructions supplémentaires et sans surcoût direct en tokens.

<!--more-->

## Quand l'IA prend un peu la confiance

C'est la première fois que je parle d'IA ici. En tant que développeur de carrière, j'ai toujours eu un peu de mal à accepter l'IA. Mais force est de constater que depuis un an, les progrès faits par les agents de code s'imposent face au développement manuel. Bref... j'utilise l'IA, et Codex en particulier, en direct sur ma machine (perso, je précise), pas dans un conteneur Docker ou autre.

Je m'en sers comme tout le monde pour développer des outils et des applications de toutes sortes, et en ce moment pour faire le site d'e-commerce de la société d'un ami.

Le site est en full JavaScript avec un serveur Node.js, du SSR et toute l'usine. C'est top de cadrer les tâches pour Codex, qui les enchaîne à un rythme effréné. Le truc avance à fond. J'ai fait plus en 3 mois que je n'aurais fait en un an. La dernière fonctionnalité en date est le scrolling continu sur les listes d'articles. Vous voyez venir le truc ? Codex, dans son immense professionnalisme, a testé ce qui se passerait si un utilisateur allait à la page 1000 directement, avant d'avoir implémenté le VirtualScroll.

Ce qui se passe, c'est que **le PC se met en PLS et freeze au point qu'il est même impossible de kill des process**. Obligé de redémarrer le PC pour reprendre la main.

Cette aventure s'est reproduite la semaine suivante avec une autre fonctionnalité. J'ai alors commencé à chercher un moyen de protéger mon système de ces dérives.

## Comment on en arrive là

Un agent comme Codex qui s'exécute en local et en direct sur votre machine se substitue plus ou moins à vous pour les tâches de développement. Il fait tout ce que vous pourriez faire pour accomplir une tâche, et il le fait avec vos permissions et en votre nom. Il va donc modifier le code, mais il va aussi lancer les tests unitaires, les tests d'intégration... Il va aussi faire les tests « manuels », lancer l'application et chercher à voir ce que ça donne. Et il fait tout ça avec une certaine inventivité, plus précisément avec toute l'inventivité d'Internet. Mais contrairement à vous, il ne réfléchit pas. Il ne fait qu'établir des statistiques sur les approches les plus probables qu'il a trouvées durant son apprentissage.

En réalité, c'est bien plus complexe que ça, mais on s'en fout. Il faut juste comprendre qu'il ne réfléchit pas et qu'il n'a pas 20 ans d'expérience. Il a juste toute la connaissance du monde, mais pas le recul pour l'utiliser. Il ne sait donc pas que s'il essaye d'afficher 10 000 produits sur une page Internet, le navigateur explose. C'est juste le truc le plus probable statistiquement à faire après avoir fait un dev front.

Donc un agent lancé va se permettre de lancer en tâche de fond une grande quantité de processus, que ce soit pour les serveurs MCP, les builds, les navigateurs ou les sous-agents, qui eux aussi lancent des process à leur tour. Et si on n'y fait pas attention, tout ce petit monde va gentiment saturer votre PC jusqu'à la paralysie.

### Et le bac à sable alors ?

Les agents opèrent normalement dans une sandbox, une zone dans laquelle ils sont un minimum contraints pour éviter les gros dérapages. La sandbox limite les actions, les commandes et les lectures/écritures de données en dehors du répertoire de lancement de l'agent.

Dans les faits, les agents ne font que peu de cas de la sandbox. La consigne que vous donnez à l'agent et la quantité de skills et de fichiers `AGENTS.md` font qu'il finit toujours par trouver une « interprétation » d'une consigne qui l'autorise à sortir de sa sandbox. En plus de ça, la sandbox ne limite pas les agents dans leur usage des ressources, et même si les agents se contraignaient strictement à la sandbox, **cela ne limiterait pas le problème de freeze**.

## La skill de tous les espoirs

Après le deuxième freeze et le redémarrage de mon PC, j'ai donc commencé à chercher une solution à ce problème de ressources. Et en bon utilisateur d'IA que je suis, j'ai demandé à ChatGPT s'il n'y avait pas moyen de limiter l'usage des ressources par l'agent. Je pense que je n'ai pas été très bon sur le prompt et, quand il m'a proposé une skill pour expliquer aux agents de ne pas éclater mon système, j'ai dit « super ».

Codex et moi avons donc commencé à créer une skill `resource-guard` qui explique qu'il ne faut pas consommer trop et comment ne pas consommer trop. La skill contenait un script que les agents pouvaient utiliser pour wrapper le lancement des tests et des sous-processus et qui limitait les ressources disponibles pour les commandes wrappées.

Une petite modif du fichier `AGENTS.md` pour lui donner la consigne de toujours utiliser `resource-guard` pour lancer les tests, et voilà.

Je teste ça sur les premières fonctionnalités. Je vois qu'il utilise le script et que mon **PC arrête de freezer** les vidéos Netflix quand Codex lance les tests. C'est cool, tout fonctionne.

Mais après une semaine d'utilisation, j'ai l'impression que la consommation de tokens a augmenté. La conso de tokens, ce n'est pas une science exacte, mais certains écarts restent très visibles. Je ne sais pas si cela vient de cette nouvelle skill, mais ça me fait me poser la question. Est-ce que cette solution est la bonne ?

## Systemd et cgroups v2 : utiliser les mécanismes natifs de Linux

J'ai fini par regarder ce que fait le script wrapper de process présent dans la skill.

> Là, vous vous dites « Roh, le nul, il a même pas regardé ce que l'IA lui a généré ! »
> Ben ouais, la flemme et l'assistanat, ça arrive vite. Après, je choisis mes batailles aussi et, sur ce coup, je n'avais pas de temps à perdre.

Je vois qu'il utilise systemd et les cgroups v2.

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

Ce qu'il faut retenir, c'est qu'un agent n'a pas de limite, ni en termes de ressources ni en termes de solutions pour les consommer. On peut lui demander de s'autolimiter via une skill ou un fichier `AGENTS.md`, mais le résultat n'est pas garanti. Le mieux est de demander au système de lui imposer ces limites.

Les cgroups v2 et les slices sont une façon de le faire. Cela permet de limiter les ressources de l'agent. Mais ce n'est pas une solution de cloisonnement.

Cette approche fonctionne avec les systèmes Linux basés sur systemd, quel que soit l'agent. Que ce soit Claude Code, Codex, Gemini ou un autre, le fonctionnement est identique. Seul l'alias changera.
