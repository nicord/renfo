# Renfo — lecteur de séance

Un chronomètre de renforcement musculaire pour le téléphone : bips à chaque changement d'étape, aperçu de l'exercice suivant, écran maintenu allumé, fonctionnement hors ligne après le premier chargement. Une seule page HTML, sans dépendance ni build.

**Page :** https://nicord.github.io/renfo/

## Utilisation

Le programme de la séance est décrit dans l'URL, après le `#` :

```
https://nicord.github.io/renfo/#@reprise
https://nicord.github.io/renfo/#@echauf-court,[bridge-band,abd,clam,r60]x2,plank:45
https://nicord.github.io/renfo/#bridge,abd:30,r45,~Marche~60
```

Ce qui suit le `#` n'est jamais envoyé au serveur : la page lit le programme localement. Sans `#`, la séance type `@reprise` s'ouvre par défaut.

Le bouton ☰ ouvre l'éditeur du programme, avec « Copier le lien », le déroulé complet, les fiches détaillées des exercices et le catalogue des identifiants.

## Syntaxe

Le programme est une liste d'éléments séparés par des virgules (hors crochets). Espaces autour des éléments ignorés.

| Élément | Sens |
|---|---|
| `id` | un exercice, avec sa durée par défaut |
| `id:45` | le même exercice avec une durée de 45 s |
| `r45` | repos de 45 s. Remplace le repos automatique qui précède ; s'il n'y en a pas, ajoute un repos. `r` seul = 30 s |
| `[a,b,c]x2` | groupe répété 2 fois (étapes affichées « Tour 1 », « Tour 2 »). `x` optionnel (`[a,b]` = une fois), de 1 à 10 répétitions |
| `@nom` | séance type ou échauffement prédéfini, développé en place (voir la liste ci-dessous) |
| `~Nom~40` | étape libre de 40 s, pour un exercice absent de la base (suivie d'un repos automatique de 25 s) |

Règles :

- **Repos automatique** : chaque exercice est suivi du repos défini dans la base (colonne « Repos » ci-dessous). Un `rNN` juste après un exercice remplace ce repos au lieu de s'y ajouter. Le repos final de la séance est supprimé.
- **Exercices à deux côtés** (colonne « Côtés ») : dédoublés automatiquement, DROITE puis GAUCHE, chaque côté ayant son repos.
- **Imbrication** : les groupes et les `@nom` peuvent s'emboîter (6 niveaux maximum), par exemple un `@nom` dans un groupe.
- **Erreurs** : exercice ou séance type inconnu, groupe ou étape libre mal formé, programme vide. Le message s'affiche dans la page.
- **Phases affichées** : « Échauffement » et « Gainage » viennent de l'exercice ; le reste est « Bloc », ou « Tour N » dans un groupe répété.

## Séances types

À appeler avec `@nom`. Elles s'emboîtent : `@reprise` appelle `@echauf`.

| Nom | Titre | Programme |
|---|---|---|
| `@echauf` | Échauffement complet | `hip,swing-ap,swing-lat,knees,r30` |
| `@echauf-court` | Échauffement court | `hip:90,swing-ap:45,swing-lat:45,r20` |
| `@reprise` | Reprise · poids de corps (léger) | `@echauf,[bridge,abd,clam,sldl,r60]x2,[plank]x2,[sp-knees:25]x2` |
| `@maintenance` | Maintenance · élastique | `@echauf-court,[bridge-band,monster,abd-band,clam,sldl-w,r60]x2,[plank:45]x2,[sp-feet]x2` |
| `@entretien` | Entretien court (1 tour) | `@echauf-court,bridge-band,abd,clam,sldl,r45,abd:40,clam:40,r30,plank:45,sp-any` |
| `@sans-materiel` | Sans matériel (voyage) | `@echauf-court,[bridge-sl:55,step-up,abd,clam,sldl,r60]x2,[plank:45]x2,[sp-any]x2` |

Sans `#`, `@reprise` s'ouvre par défaut. Une séance type se modifie en la recopiant dans l'éditeur (☰) puis en changeant ce qu'on veut ; le lien copié contient alors le programme complet.

## Exercices

Durée et repos en secondes. « Côtés » : l'exercice est dédoublé droite / gauche.

| Id | Exercice | Phase | Durée | Repos | Côtés | Dose affichée |
|---|---|---|---|---|---|---|
| `hip` | Cercles de hanche | Échauffement | 90 | 0 | | 10 par sens, par jambe |
| `swing-ap` | Balancements de jambe, avant / arrière | Échauffement | 60 | 0 | | ~15 par jambe |
| `swing-lat` | Balancements de jambe, latéraux | Échauffement | 60 | 0 | | ~15 par jambe |
| `knees` | Marche sur place, genoux hauts | Échauffement | 45 | 0 | | 45 s |
| `bridge` | Pont fessier | Bloc | 85 | 30 | | 12 reps, tempo 2-3-2 |
| `bridge-band` | Pont fessier, élastique | Bloc | 105 | 30 | | 15 reps, élastique, 2-3-2 |
| `bridge-sl` | Pont fessier unijambiste | Bloc | 55 | 20 | oui | 10 reps par jambe, 2-3-2 |
| `monster` | Monster walk latéral | Bloc | 40 | 25 | | 8 pas aller / 8 retour |
| `abd` | Abduction couchée sur le côté (dos au mur) | Bloc | 40 | 20 | oui | 12 reps lentes (ou série longue + 10 s de maintien) |
| `abd-band` | Abduction couchée avec élastique | Bloc | 40 | 20 | oui | 12 reps + 10 s de maintien |
| `clam` | Coquille (clamshell) | Bloc | 40 | 20 | oui | série longue + 10 s de maintien |
| `bal` | Équilibre unipodal | Bloc | 40 | 0 | oui | 40 s par pied |
| `sldl` | Single leg deadlift (soulevé de terre unijambiste) | Bloc | 45 | 20 | oui | 8 reps lentes, sans poids |
| `sldl-w` | Single leg deadlift chargé (un seul altère) | Bloc | 55 | 25 | oui | 8 reps, 10 kg côté opposé, 3 s de descente |
| `step-up` | Montée de marche lente | Bloc | 70 | 25 | | 8 par jambe, 2 s haut / 3 s bas |
| `plank` | Planche ventrale | Gainage | 30 | 30 | | |
| `sp-knees` | Planche latérale sur les genoux | Gainage | 25 | 20 | oui | |
| `sp-feet` | Planche latérale sur les pieds | Gainage | 30 | 20 | oui | |
| `sp-any` | Planche latérale (genoux ou pieds) | Gainage | 30 | 20 | oui | |

Chaque exercice a une fiche : mise en place, exécution, erreurs à éviter, ce qu'il vise.

## Ajouter un exercice ou une séance type

Toute la base est un bloc JSON dans `index.html` (`<script type="application/json" id="db">`). Il n'y a pas de code à modifier :

- un exercice : ajouter une entrée dans `ex` (champs `t` titre, `p` phase, `d` durée par défaut en secondes, `rest` repos automatique après, `sides` pour droite/gauche, `s` dose affichée, `cue` consigne du bandeau, `m` `e` `w` `g` pour la fiche) ;
- une séance type : ajouter une entrée dans `presets` (`t` titre, `p` programme, dans la même syntaxe que l'URL).

Le JSON doit rester valide : sans virgule en trop, et les guillemets doubles dans les textes remplacés par « » ou échappés.

## Confidentialité

Le dépôt est public : il ne contient que du contenu générique (fiches d'exercices et séances types). Aucune donnée personnelle, historique de santé ni séance datée ne doit y figurer. Les programmes individuels vivent uniquement dans des liens, hors de ce dépôt.