<p align="center">
  <img src="assets/banner.svg" alt="Tronc Commun — 42 Le Havre" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/langage-C-00599C?style=flat-square&logo=c&logoColor=white" alt="C">
  <img src="https://img.shields.io/badge/norme-42-4fb9bd?style=flat-square" alt="Norme 42">
  <img src="https://img.shields.io/badge/plateforme-Linux-333?style=flat-square&logo=linux&logoColor=white" alt="Linux">
  <img src="https://img.shields.io/badge/progression-14%20%2F%2021-e7a54a?style=flat-square" alt="Progression">
</p>

<p align="center">
  Mes projets du <b>tronc commun</b> de l'école <b>42</b> : du C bas niveau, sans librairie standard
  (ou presque), écrit à la Norme.
</p>

---

## 📚 Sommaire

- [Avancement](#-avancement)
- [Projets du dépôt](#-projets-du-dépôt)
  - [libft](#-libft) · [ft_printf](#-ft_printf) · [get_next_line](#-get_next_line)
  - [so_long](#-so_long) · [push_swap](#-push_swap) · [minitalk](#-minitalk)
- [Compiler et lancer](#-compiler-et-lancer)
- [Structure](#-structure)

---

## 🗺️ Avancement

<p align="center">
  <img src="assets/tronc_commun.png" alt="Holy Graph 42" width="560">
  <br><sub>Mon Holy Graph actuel : en turquoise les projets validés, cub3d en cours.</sub>
</p>

| Cercle | Projet | Statut |
|:---:|---|:---:|
| 0 | `libft` | ✅ 125 % |
| 1 | `ft_printf` · `get_next_line` · `Born2beroot` | ✅ |
| 2 | `push_swap` · `minitalk` · `so_long` | ✅ (sans bonus pour push_swap et so_long) |
| 2 | Exam Rank 02 | ✅ |
| 3 | `Philosophers` · `minishell` | ✅ |
| 3 | Exam Rank 03 | ✅ |
| 4 | `NetPractice` · `CPP 00 → 04` | ✅ |
| 4 | `cub3d` | 🔄 en cours |
| 4 | Exam Rank 04 | 🚧 à passer |
| 5 | `CPP 05 → 09` | 🚧 à faire |
| 5 | `Inception` · `ft_irc` | 🚧 à faire |
| 5 | Exam Rank 05 | 🚧 à passer |
| 6 | `ft_transcendence` | ✅ |
| 6 | Exam Rank 06 | 🚧 à passer |

> Ce dépôt contient les projets des cercles 0 à 2. Les autres sont dans des dépôts séparés.

---

## 🧩 Projets du dépôt

### 📦 libft

> Recoder une partie de la libc, puis l'étendre.

Ma bibliothèque perso, réutilisée dans tous les projets suivants : fonctions de `<ctype.h>`,
`<string.h>` et `<stdlib.h>` (`ft_strlen`, `ft_memcpy`, `ft_atoi`, `ft_calloc`…), des utilitaires en plus
(`ft_split`, `ft_itoa`, `ft_strjoin`, `ft_putnbr_fd`…) et, en **bonus**, une liste chaînée
(`ft_lstnew`, `ft_lstadd_back`, `ft_lstmap`…).

```bash
make -C libft          # → libft.a
make -C libft bonus    # + fonctions ft_lst*
```

---

### 🖨️ ft_printf

> Recoder `printf` grâce aux fonctions variadiques (`va_list`).

| Format | Rôle |
|:---:|---|
| `%c` `%s` | caractère, chaîne |
| `%d` `%i` `%u` | entier signé / non signé |
| `%x` `%X` | hexadécimal minuscule / majuscule |
| `%p` | adresse mémoire |
| `%%` | le caractère `%` |

```c
int n = 42;
ft_printf("%s = %d (0x%x) à l'adresse %p\n", "n", n, n, &n);
```

---

### 📄 get_next_line

> Lire un fichier **ligne par ligne**, quelle que soit la taille du buffer.

À chaque appel, la fonction lit le descripteur par blocs de `BUFFER_SIZE` octets jusqu'à trouver un
`\n`, renvoie la ligne, et garde le reste dans une **variable statique** pour l'appel suivant.

<p align="center"><img src="assets/gnl.svg" alt="Fonctionnement de get_next_line" width="720"></p>

```c
int   fd = open("fichier.txt", O_RDONLY);
char *line;

while ((line = get_next_line(fd)))
{
    printf("%s", line);
    free(line);
}
```

---

### 🎮 so_long

> Un petit jeu 2D en vue du dessus avec la **MiniLibX**.

Hello Kitty doit ramasser **toutes les fraises** avant de rejoindre l'**arc‑en‑ciel** pour sortir.
Le nombre de déplacements s'affiche dans la fenêtre et dans le terminal.

<p align="center"><img src="assets/so_long_map3.png" alt="so_long — map3" width="100%"></p>
<p align="center"><img src="assets/so_long_map4.png" alt="so_long — map4" width="560"></p>

<p align="center"><img src="assets/so_long_sprites.png" alt="Sprites" width="420"></p>

| Caractère | Élément | Sprite |
|:---:|---|---|
| `P` | joueur | Hello Kitty |
| `C` | objet à ramasser | fraise |
| `E` | sortie | arc‑en‑ciel |
| `1` | mur | bloc |
| `0` | sol | fond |

Avant de lancer le jeu, la carte `.ber` est vérifiée : forme rectangulaire, entourée de murs,
exactement un `P` et un `E`, au moins un `C`, et un **flood fill** s'assure que tout est atteignable.
Le dossier [`invalid/`](NewSoLong/invalid) contient 38 cartes de test qui doivent être refusées.

**Contrôles :** `Z Q S D` ou les flèches · `Échap` ou la croix pour quitter.

```bash
cd NewSoLong && make
./so_long valid/map3.ber
```

---

### 🔢 push_swap

> Trier une pile d'entiers avec **deux piles** et un jeu d'instructions limité, en un minimum de coups.

Les nombres sont d'abord remplacés par leur **rang** (0 à n‑1), puis triés avec un **radix sort binaire** :
à chaque passage, on regarde un bit de l'index pour décider si l'élément part dans B ou reste dans A.

<p align="center"><img src="assets/push_swap.svg" alt="Radix sort dans push_swap" width="720"></p>

```bash
cd push_swap && make
./push_swap 42 -7 13 0
# pb
# ra
# ...
```

Les erreurs (doublons, non‑nombres, dépassement d'`int`) affichent `Error`.

---

### 📡 minitalk

> Faire communiquer deux processus avec **uniquement deux signaux UNIX** : `SIGUSR1` et `SIGUSR2`.

Le client envoie chaque caractère **bit par bit** au serveur (`SIGUSR1` = 1, `SIGUSR2` = 0). Le serveur
reconstruit l'octet, l'affiche au 8ᵉ bit et renvoie un **accusé de réception** après chaque bit :
le client attend cette réponse avant d'envoyer le suivant, donc aucun signal n'est perdu.

<p align="center"><img src="assets/minitalk.svg" alt="Protocole minitalk" width="720"></p>

```bash
cd Minitalk && make
./server                  # affiche son PID
./client <PID> "Salut 42 !"
```

---

## 🛠️ Compiler et lancer

Tous les projets se compilent avec `-Wall -Wextra -Werror` et ont les règles classiques :

| Règle | Effet |
|---|---|
| `make` | compile le projet |
| `make clean` | supprime les fichiers objets |
| `make fclean` | supprime aussi le binaire / la librairie |
| `make re` | recompile tout |

> `so_long` a besoin de X11 : `sudo apt install libx11-dev libxext-dev libbsd-dev`.

---

## 📁 Structure

```
NewTroncCommun/
├── libft/               # bibliothèque C perso
├── ft_printf_tmax530/   # ft_printf
├── NewGetNextLine/      # get_next_line
├── NewSoLong/           # so_long (MiniLibX, sprites, cartes valides et invalides)
├── push_swap/           # push_swap
├── Minitalk/            # client / serveur
└── assets/              # images du README
```

---

<p align="center">
  Fait par <a href="https://github.com/Sinayel">Sinayel</a> · 42 Le Havre
</p>
