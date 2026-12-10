---
title: Activer le niveau Agronomist
product: Hectare Mini
language: fr
firmware: 2.2.8
url: https://docs.agriwelt.com/fr/mini/enable-agronomist-level.html
---

# Activer le niveau Agronomist

Les étapes, avec l'écran de chacune, pour passer le Hectare Mini au niveau Agronomist ou Service avant de modifier des réglages, puis revenir au niveau Operator.

Les paramètres des capteurs, la largeur de travail, les étalonnages et la configuration des appareils exigent le niveau **« Agronomist »** (agronome). Le niveau **« Service »** (service après-vente) s'active de la même façon. Ce que chaque niveau ouvre : [Niveaux d'accès](access-levels.md).

Il vous faut le code PIN de ce boîtier pour ce niveau. Il diffère d'un boîtier à l'autre ; le revendeur vous le donne.

::: steps
1. Sur l'écran d'accueil, appuyez sur **« MENU »**. Le menu principal s'ouvre.

   ![Le menu principal.](figures/menu-main)

2. Sélectionnez **« Settings »** (réglages) avec **« UP »** / **« DOWN »** et appuyez sur **« MENU »**. Le menu **« Settings »** s'ouvre.

3. Appuyez sur **« DOWN »** jusqu'à sélectionner **« User »** (utilisateur) — c'est la dernière rubrique. Appuyez sur **« PLUS »** jusqu'à lire **« Agronomist »** (ou **« Service »**).

   ![« User » réglé sur Agronomist.](figures/menu-settings-user)

4. Appuyez sur **« MENU »**. Le clavier de saisie du code PIN s'ouvre avec **« Enter your PIN: »** (saisissez votre code PIN) ; la ligne sous l'invite identifie ce boîtier. Saisissez le code PIN sur le [clavier numérique](number-pad.md) et touchez **« OK »** ou appuyez sur **« MENU »**.

   ![Le clavier de saisie du code PIN.](figures/user-agronom-pin)

5. Le boîtier affiche un instant le nom du nouveau niveau et revient au menu **« Settings »**, qui présente maintenant les rubriques de ce niveau — par exemple **« Seeding machine parameters »** (paramètres du semoir).

   ![Le boîtier confirme le nouveau niveau.](figures/user-agronom-done)

6. Appuyez sur **« BACK »** pour quitter le menu.
:::

Si le code PIN est faux — ou s'il correspond à un autre niveau que celui choisi à l'étape 3 — le boîtier affiche un instant **« Invalid PIN »** (code PIN incorrect) et rouvre le clavier. Saisissez-le de nouveau, ou appuyez sur **« BACK »** pour abandonner ; le niveau reste inchangé.

> **AVERTISSEMENT**
>
> **Aux niveaux « Agronomist » et « Service », aucune fenêtre d'alarme n'est affichée.** Une fois terminé, revenez au niveau **« Operator »** : répétez les étapes 1 à 3, choisissez **« Operator »** avec **« MINUS »** et appuyez sur **« MENU »** — aucun code PIN n'est demandé en descendant. Éteindre puis rallumer le boîtier produit le même effet.

Quand vous redescendez, les alarmes encore vraies s'affichent l'une après l'autre — voir [Niveaux d'accès](access-levels.md#what-happens-to-the-alarms-while-the-level-is-high).
