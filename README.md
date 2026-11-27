# GetNextLine42
# get_next_line — Lecture Ligne par Ligne de Descripteurs de Fichiers

Fonction utilitaire en **C** permettant de lire un fichier ou un flux (`stdin`, socket, fichier texte) ligne par ligne, quelle que soit la taille de tampon définie à la compilation (`-D BUFFER_SIZE=n`).

### Points clés
- Conservation de l'état de lecture entre deux appels successifs via une variable statique.
- Gestion simultanée de plusieurs descripteurs de fichiers (*multi-fd*) sans fuite mémoire ni perte de données.

### Compilation

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c
```

### Stack
<kbd>C</kbd> <kbd>File Descriptors</kbd> <kbd>Static Memory</kbd> <kbd>Buffer Management</kbd>
