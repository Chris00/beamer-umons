# Thème `beamer` respectant la charte de l'UMONS

## Installation

Avec TeX Live ou MacTeX, quel que soit votre système d'exploitation,
exécutez dans un terminal (sous Windows, utilisez Git Bash) :

```sh
git clone https://github.com/Chris00/beamer-umons \
  "$(kpsewhich -var-value TEXMFHOME)/tex/latex/beamer-umons"
```

Sur Overleaf, ou sans installation : copier les trois fichiers `.sty`
dans le dossier de votre document.

Le logo `UMONS` est dans l'archive
[memoire-umons.tgz](https://github.com/Chris00/latex-umons/releases).

## Utilisation

```latex
\documentclass[compress]{beamer}
\usetheme[navigation]{UMONS}

\title[Titre court]{Titre complet de votre exposé}
\author[P. Nom]{Prénom Nom}
\institute[(UMONS)]{Département de Mathématique\\
  Université de Mons\\[2ex]
  \includegraphics[height=4ex]{UMONS}}
\date[12/05/27]{12 mai 2027}

\begin{document}
\begin{frame}[plain, noframenumbering]
  \maketitle
\end{frame}
...
```

- **Formes courtes** (entre crochets) : elles vont dans le bandeau du
  bas, où la place est comptée.  À gauche, l'auteur et l'institut ; au
  centre, le titre ; à droite, la date et le numéro de page.
- **`plain, noframenumbering`** : pas de bandeaux sur la page de titre
  et elle ne compte pas pour les pages des transparents.

Un exemple complet : [example.tex](example.tex).

## Options du thème

| Option | Effet |
|---|---|
| `navigation` | barre du haut : les sections et un carré par transparent |
| `no-subsection` | n'y montre que les sections |
| `no-totalframenumber` | « 5 » au lieu de « 5 / 20 » |

La barre de navigation est construite avec les `\section` : sans elles,
elle reste vide.  L'option `compress` de la classe met tous les carrés
sur une seule ligne, ce qui laisse plus de place au contenu.

## Couleurs

Le thème définit `umons-red`, `umons-turquoise` et `umons-gray` :

```latex
\alert{important}% rouge UMONS
\textcolor{umons-red}{...}
\draw[umons-turquoise, thick] (0,0) -- (1,0);
```

Pour du texte, préférer le rouge.  Le turquoise et le gris sont trop
clairs sur fond blanc (contraste d'environ 3 contre 1, alors que 4,5 est
recommandé) : les réserver aux traits, aux fonds et aux dessins.
