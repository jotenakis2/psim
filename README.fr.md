# psim

Français · [English](README.md)

`psim` met en forme la sortie de `ps` : tableau aligné, couleurs, totaux, tri,
filtre, arbre des processus, et un mode dynamique avec raccourcis clavier.
Le même binaire reste utilisable dans un pipe ou une redirection, sans séquence
ANSI ni troncature.

Version 1.21 — GPLv3. Auteur original : jotenakis.

![psim — arbre des processus, arguments et bandeau CPU instantané](screenshot.png)

*Affichage complet, arbre des processus, arguments, et bandeau CPU instantané
sous le pied de page.*

## Fonctionnalités

- **Mode dynamique** sur un terminal (rafraîchissement, tri, filtre, sélection,
  détails, fin de processus) et **mode statique** avec `--N`, `--watch 0` ou
  hors terminal.
- **Tri** par PID, PPID, %CPU, mémoire résidente, nice, utilisateur ou commande.
- **Filtre** ERE (utilisateur, commande, arguments), en option ou en direct avec
  `/`.
- **Arbre des processus** (`-t`, touche `t`) : hiérarchie des `ppid`, les frères
  suivent le tri actif. Un parent absent de la vue donne une forêt, pas une
  branche coupée.
- **%CPU** réel, par cœur (défaut) ou en pourcentage de la machine (`-M`) ; le
  pied de page, `TOTAL (affiché)`, reste toujours en % de la machine.
- **Bandeau CPU** : trois lignes de braille sous le pied de page avec le CPU
  *instantané* de la machine (deux relevés de `/proc/stat`, badge
  `instant cpu N %`), 12 niveaux sur `2 × largeur` échantillons ; `b` le masque,
  `BAND=0..3` dans la configuration.
- **Sortie propre** dans un pipe : `psim > liste.txt`, `psim -k | grep ssh`.
- **Configuration** validée clé par clé (`~/.config/psim/default.conf`), jamais
  évaluée comme du shell.
- **Souris** : clic = sélection, double-clic = détails.
- Terminal toujours restauré (trap `EXIT` + signaux), journal borné avec
  rotation.
- **Interface bilingue** : français ou anglais, selon la locale (voir
  [Langue de l'interface](#langue-de-linterface)).

## Dépendances

- `bash`
- `ps` (procps-ng)
- `awk` : gawk, mawk ou busybox awk
- `tput` (optionnel)

## Installation

```bash
git clone https://github.com/jotenakis2/psim.git
cd psim
make install
```

Par défaut, `make install` installe dans `~/.local` :

| Élément | Destination |
| --- | --- |
| binaire | `~/.local/bin/psim` |
| complétion zsh | `~/.local/share/zsh/completions/_psim` |
| page de manuel (EN) | `~/.local/share/man/man1/psim.1` |
| page de manuel (FR) | `~/.local/share/man/fr/man1/psim.1` |

`~/.local/share/zsh/completions` doit figurer dans `$fpath` (c'est le cas de la
configuration zsh d'Omarchy) ; un nouveau shell charge alors la complétion.

Les répertoires sont configurables :

```bash
make install PREFIX=/usr/local              # installation système
make install MANDIR=/usr/share/man          # manuels ailleurs
make install DESTDIR=/tmp/pkg PREFIX=/usr   # empaquetage
make uninstall                              # retrait
make check                                  # shellcheck --enable=all
```

Sans installation, le script est autonome : `./psim`.

## Documentation

`man psim` après installation, ou directement depuis le dépôt :

```bash
man ./man/psim.1
man ./man/fr/psim.1
```

## Utilisation

```
psim [OPTIONS] [--N]
```

| Option | Effet |
| --- | --- |
| `-p`, `--pid` | tri par PID |
| `-P`, `--ppid` | tri par PPID |
| `-m`, `--mem` | tri par mémoire résidente |
| `-c`, `--cpu` | tri par %CPU |
| `-N`, `--nice` | tri par valeur nice |
| `-u`, `--user` | tri par propriétaire |
| `-C`, `--cmd` | tri par commande |
| `-t`, `--tree` | hiérarchie des processus (arbre des ppid) |
| `--no-tree` | annuler `--tree` (y compris `TREE=1` de la configuration) |
| `-n`, `--newbie` | affichage simplifié (PID USER MiB %CPU CMD) |
| `--normal` | colonnes complètes (annule `--newbie`) |
| `-k`, `--kernel` | inclure les threads noyau |
| `-K`, `--kernel-only` | uniquement les threads noyau |
| `-T`, `--threads` | une ligne par thread utilisateur (colonne TID) |
| `--no-threads` | annuler `--threads` (y compris `THREADS=1` de la configuration) |
| `-g`, `--filter MOTIF` | filtre ERE (utilisateur + commande + arguments) |
| `-w`, `--watch N` | rafraîchir toutes les N s, décimales acceptées (`0` = statique) |
| `-H`, `--no-header` | masquer l'entête |
| `--header` | afficher l'entête (annule `-H`, `HEADER=0` ; aussi en mode statique/`--0`) |
| `-F`, `--no-footer` | masquer le pied de page |
| `--footer` | afficher le pied de page (annule `-F`, `FOOTER=0` ; aussi en mode statique/`--0`) |
| `-O`, `--fullcmd` | chemin complet et arguments |
| `-0`, `--no-color` | sans couleurs |
| `-M`, `--machine-cpu` | %CPU des lignes en pourcentage de la machine (le pied reste en % machine) |
| `--per-core` | %CPU par cœur (défaut) |
| `--no-config` | ignorer le fichier de configuration |
| `--lang fr\|en` | imposer la langue de l'interface |
| `--debug` | ne pas masquer les erreurs `ps`/`awk` |
| `--N` | N premiers processus, une seule fois (`0` : tout) |
| `-v`, `--version` | version |
| `-h`, `--help` | aide complète |

Les options courtes se groupent (`-pn`, `-w5`, `-gfirefox`).

### Exemples

```bash
psim                        # moniteur temps réel
psim -g 'firefox|telegram'  # filtrer
psim --20                   # 20 premiers processus, une seule fois
psim -K --0                 # threads noyau uniquement
psim -t -c                  # arbre trié par CPU
psim -k | grep kworker      # dans un pipe
```

## Raccourcis (mode dynamique)

| Touche | Action |
| --- | --- |
| `/` | filtre interactif (Entrée valide, Échap annule, Ctrl-U efface) |
| `c` `m` `p` `P` `N` `u` `C` | tri CPU / mémoire / PID / PPID / nice / utilisateur / commande |
| `t` | arbre des processus |
| `T` | threads utilisateur on / off |
| `k` | threads noyau : masqués / inclus / seuls |
| `h` `f` | entête / pied de page |
| `b` | bandeau CPU on / off |
| `M` | %CPU machine ou par cœur |
| `←` `→` | affichage simplifié / étendu |
| `↑` `↓` | sélectionner (maintenir accélère) ; Échap relâche |
| `PgUp` `PgDn` `Home` `End` | défilement de la vue |
| `Entrée` / `d` | détails du processus sélectionné (la fiche défile : `↑` `↓` `PgUp` `PgDn` `Home` `End`) |
| `x` / `X` | TERM / KILL, après confirmation |
| `+` `-` | intervalle de rafraîchissement : 1 s, 0,5 s, 0,25 s |
| `F` | gel (arrête l'échantillonnage) / reprise |
| `o` | options |
| `?` | aide en sur-impression |
| `q` | quitter |

Clic : sélection de la ligne ; double-clic : détails.
`Maj+clic` laisse la sélection de texte du terminal opérationnelle.
`PID 1`, `psim` et ses propres parents sont refusés à la terminaison.

## Bandeau CPU

Trois lignes de braille sous le pied de page, sur toute la largeur, avec un
badge `instant cpu N %` aligné à droite de la première.

```
TOTAL (affiché)      4682   61.8   23/182 proc
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣀⣠⣴⣶⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿   instant cpu  68 %
⠀⠀⠀⠀⣀⣀⣤⣤⣶⣶⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿
⣀⣀⣤⣤⣶⣶⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿
```

C'est la seule mesure **instantanée** de psim : deux relevés de `/proc/stat`
(première ligne, tous les cœurs) donnent la part occupée de la machine, là où
le `%CPU` des lignes reste la moyenne que `ps` rapporte sur la vie de chaque
processus — une valeur qui ne bouge presque pas d'un rafraîchissement à
l'autre.

- un caractère braille porte 2 points en largeur et 4 en hauteur : la bande
  fait `2 × largeur` échantillons de large et `4 × hauteur` niveaux (12 sur
  trois lignes, paliers de 8,3 %) ;
- la fenêtre est de `2 × largeur` échantillons, soit 30 s à 120 colonnes et
  0,25 s ;
- une valeur non nulle allume toujours au moins un point ;
- `BAND=0..3` (défaut 3) règle la hauteur, la touche `b` masque ou rappelle la
  bande ; elle s'efface d'elle-même si le tableau ne garderait pas cinq lignes,
  et n'existe ni en pipe ni avec `--N` ;
- gelée avec le reste (`F`) : aucun échantillon n'est pris, la bande reste
  celle du moment du gel ;
- coût mesuré : ~8 ms par trame pour trois lignes de 120 colonnes, soit +0,8 %
  d'un cœur à 1 Hz.

## Configuration

`~/.config/psim/default.conf`, une clé `CLÉ=VALEUR` par ligne. Le fichier n'est
jamais interprété comme du shell ; une clé inconnue ou une valeur invalide est
signalée puis ignorée.

```conf
# affichage
NEWBIE=1          # 1 = simplifié, 0 = colonnes complètes
BAND=3            # lignes du bandeau CPU en braille sous le pied (0 = masqué)
HEADER=1
FOOTER=1
NO_COLOR=0
SHOW_OPTS=0
TREE=0
THREADS=0         # 1 = une ligne par thread utilisateur (colonne TID)
# comportement
INTERVAL=1        # secondes, décimales acceptées ; 0 = statique
KERNEL=0          # 0, 1 (inclure) ou 2 (seulement)
CPU_MODE=0        # 1 = %CPU des lignes en % machine
SORT=-%cpu        # pid, -pid, ppid, user, cmd, rss, %cpu, %mem, nice…
FILTER=
LOG=1
DEBUG=0
```

`--no-config` ignore le fichier : la session repart des valeurs par défaut.
Les options de la ligne de commande l'emportent sur la configuration.

## Fichiers

| Chemin | Rôle |
| --- | --- |
| `~/.config/psim/default.conf` | configuration |
| `~/.cache/psim/log` | journal (`LOG=1`, rotation à 256 Kio) |

## Langue de l'interface

L'interface suit la locale : la première des variables `LC_ALL`, `LC_MESSAGES`,
`LANGUAGE`, `LANG` qui est définie décide. Une valeur commençant par `fr` donne
le français, toute autre l'anglais — ainsi `LC_ALL=fr_FR.UTF-8 psim` force le
français et `LC_ALL=C psim` donne l'anglais. `--lang fr` ou `--lang en` l'emporte
sur la locale.

Cela couvre l'aide, les messages d'erreur et d'avertissement, la ligne de
statut, l'aide en surimpression, la fiche du processus, la confirmation de
terminaison, les descriptions de la complétion zsh et le journal. Les
commentaires du code restent en français, et les étiquettes techniques (`PID`,
`USER`, `MiB`, `%CPU`, `proc`) sont identiques dans les deux langues.

L'interface plein écran compte le texte en caractères : il lui faut une locale
multibyte. Quand la locale n'est pas UTF-8 (par exemple `LC_ALL=C psim`, le
moyen le plus simple d'obtenir l'anglais), psim bascule sa propre `LC_ALL` sur
`C.UTF-8` avant de dessiner, pour que les cadres restent alignés. Les pipes et
les redirections ne sont pas touchés et gardent leur sortie ASCII.

## Développement

```bash
make check        # shellcheck --enable=all (le vrai ShellCheck)
```

Après tout ajout, retrait ou changement d'option, mettre à jour ensemble :
`psim`, `completions/_psim`, `man/psim.1` et `man/fr/psim.1`.
Les deux catalogues d'interface (`CATALOG_FR`, `CATALOG_EN`) et les deux pages
d'aide se modifient toujours par paire.

## Licence

GPLv3 — voir [LICENSE](LICENSE).
