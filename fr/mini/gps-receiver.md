---
title: Réception GPS et écran d'information GPS
product: Hectare Mini
language: fr
firmware: 2.2.8
url: https://docs.agriwelt.com/fr/mini/gps-receiver.html
---

# Réception GPS et écran d'information GPS

Comment le Hectare Mini prend la vitesse d'avancement sur son récepteur GPS intégré, ce que signifie la couleur de l'icône de satellite et comment lire l'écran d'information GPS.

Le panneau est équipé d'un récepteur GPS intégré. Il fournit la vitesse d'avancement lorsque le semoir n'a ni capteur de roue ni radar, ou en complément d'un tel capteur. Tant que le récepteur a une position valide, la vitesse vient du GPS. Ce qui se passe quand la position est perdue dépend de la présence d'un capteur de roue et de la version du micrologiciel — voir [Capteur de roue et GPS ensemble](#wheel-sensor-and-gps-together).

Le récepteur est activé par l'élément de profil **GPS** : **UBX** pour le récepteur intégré (réglage normal) ou **NMEA** ; **« No »** (non) le désactive et masque l'icône de satellite.

> **IMPORTANT**
>
> **Le GPS demande un capteur de vitesse dans le profil.** Sans capteur, l'élément **GPS** revient à **« No »** lorsque le profil est enregistré. Sur un semoir sans roue d'entraînement, il suffit de régler **« Speed »** sur **« Control panel »** (panneau de commande) sans raccorder de capteur à cet endroit — cela n'occupe aucune place sur le réseau de capteurs. Dans ce cas, si le signal GPS est perdu, le panneau n'affiche aucune vitesse d'avancement jusqu'au retour de la réception.

## Capteur de roue et GPS ensemble {#wheel-sensor-and-gps-together}

Deux éléments du [profil](profile.md) décident d'où vient la vitesse d'avancement ; ils se règlent séparément. **« Speed »** indique si un capteur de roue est raccordé, et où. **« GPS »** met en marche le récepteur intégré. **« Control panel »** sous **« Speed »** désigne l'entrée de vitesse du Hectare Mini lui-même.

| **La machine a** | **« Speed »** | **« GPS »** | **La vitesse vient** |
| --- | --- | --- | --- |
| Un capteur de roue, GPS non souhaité | **« Control panel »** | **« No »** | Du capteur de roue. |
| Pas de capteur de roue | **« Control panel »**, rien de raccordé à l'entrée de vitesse | **« UBX »** | Du GPS seul. |
| Un capteur de roue et le GPS | **« Control panel »** | **« UBX »** | Du GPS ; le capteur de roue est la réserve. |

Une vitesse simulée — **« Imitation, km/h »** du [capteur de vitesse](speed-sensor.md#imitation) — est prioritaire sur les deux.

### Quand les satellites sont perdus {#when-the-satellites-are-lost}

**À partir du micrologiciel 2.2.10**, le panneau passe de lui-même au capteur de roue :

| **Ce qui se passe** | **La vitesse vient** | **Ce que vous voyez** |
| --- | --- | --- |
| Le récepteur a une position valide. | Du GPS | L'icône de satellite avec le nombre de satellites. |
| Pas de position pendant 2 secondes de suite — brouillage, forêt, hangar — ou le récepteur se tait. | Du capteur de roue | L'icône de satellite est rouge. Pendant le semis, l'alarme **« Travail sans signal GPS! »** apparaît une fois par perte — [Alarmes du capteur de vitesse](alarms-speed-sensor.md#working-without-gps-signal). |
| La position tient de nouveau 3 secondes de suite. | De nouveau du GPS | L'alarme disparaît d'elle-même. |

Les deux courts délais évitent qu'un signal instable ne fasse basculer la vitesse sans cesse. La distance et la surface ne sont pas comptées deux fois au changement.

Sur une machine **sans capteur de roue**, il n'y a rien vers quoi basculer : le panneau n'affiche aucune vitesse d'avancement jusqu'au retour des satellites. L'alarme n'apparaît pas ; l'icône de satellite rouge et les alarmes des rangs signalent la perte.

**Dans les micrologiciels jusqu'à 2.2.9**, le capteur de roue ne prend le relais que si le récepteur se tait complètement. Si le récepteur répond mais n'a pas de position, la vitesse est 0 alors que la roue tourne, et aucun message n'apparaît — seulement l'icône de satellite rouge.

> **CONSEIL**
>
> Là où la réception GPS est incertaine — brouillage, parcelles en bordure de forêt —, montez un capteur de roue et activez les deux. Le GPS mesure, le capteur de roue est la réserve, et le semis ne s'arrête pas.

## L'icône de satellite {#the-satellite-icon}

L'icône se trouve au bord droit de l'écran d'accueil, avec le nombre de satellites utilisés dans son coin inférieur droit.

![L'icône de satellite dans ses états : récepteur muet, pas de position, 3, 6 et 12 satellites.](figures/gps-satellite-icon)

| **Couleur** | **Signification** |
| --- | --- |
| Rouge | Le récepteur ne répond pas, ou il répond sans position valide — normal à l'intérieur d'un bâtiment et juste après la mise sous tension. Le nombre n'est pas affiché tant que le récepteur est muet. |
| Gris | Position valide, moins de 5 satellites. |
| Jaune | Position valide, de 5 à 7 satellites. |
| Gris | Position valide, 8 satellites ou plus. Les deux états gris ne se distinguent que par le nombre. |

## L'écran d'information {#the-information-screen}

Pour l'ouvrir, maintenez **« MENU »** sur l'écran d'accueil, sélectionnez l'icône de satellite avec **« UP »** / **« DOWN »** et appuyez sur **« MENU »**.

::: {.anatomy fig="gps-information-screen"}
1. **« GPS signal: »** (signal GPS) **« Yes »** (oui) si le récepteur répond, sinon **« No »**.
2. **Satellites** — le nombre vus et le nombre utilisés pour la position.
3. **Speed** — la vitesse telle que le semis l'utilise. En dessous de 0,5 km/h, elle affiche 0 km/h, afin qu'un semoir à l'arrêt ne compte pas de surface.
4. **raw** — la vitesse non filtrée, et si la position est valide.
5. **UTC** — date et heure du récepteur ; des zéros avant la première position valide.
6. **Compteurs de réception.** En **NMEA** : octets reçus, phrases valides, erreurs de somme de contrôle et débit en bauds détecté ; en **UBX** : octets, trames et erreurs.
7. **ring drop** — octets perdus dans le tampon de réception. Un chiffre qui augmente signifie que la liaison avec le récepteur est perturbée.
8. **BACK** quitte l'écran.

L'écran d'information GPS, récepteur réglé sur NMEA, sur le banc.
:::

L'écran ne fait qu'afficher ; rien n'y est modifiable, et aucun code d'accès n'est nécessaire.
