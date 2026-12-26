# Thème `beamer` respectant la charte de l'UMONS

Dans `~/texmf/tex/` faire `git clone https://github.com/Chris00/beamer-umons`.

Dans l'entête du fichier TeX utilisant la classe `beamer` (typiquement
avec l'option `compress`), insérer :

```latex
\usetheme[navigation]{UMONS}
```

Pour configurer la première page vous pouvez par exemple utiliser :

```latex
\title{Titre de votre exposé}
\institute[(UMONS)]{Département de Mathématique\\
  Université de  Mons\\[2ex]
  \includegraphics[height=4ex]{UMONS}}
```

Le logo est disponible dans l'archive
[memoire-umons.tgz](https://github.com/Chris00/latex-umons/releases).
