# ucsf-colors
LaTeX macros for colors in the UCSF brand guidelines

## Installation
1. Copy the subfolder and its contents (`./ucsf-colors`) to your TeX path (OSX default path would be `~/Library/texmf/tex/latex/ucsf-colors`)
2. Refresh the filename database by running `texhash`

## Usage
In your preamble:
```
\usepackage{ucsf-colors}
```

In your document:
```
\ucsf-color[navy]{Your text here}
```

Supported colors are named in the UCSF Brand document: https://identity.ucsf.edu/brand-guide/color

You can reference colors by their code (e.g., `\ucsf-color[A2]{Your text here}`), their code and name (e.g., `\ucsf-color[H3-Magenta]{Your text here}`),
or their name (e.g., `\ucsf-color[magenta]{Your text here}`). Color names only work for named colors, meaning I didn't give any new names not in the brand docs.
Color names and codes are not case-sensitive.

## Prerequisites
* `xcolor`
* `xparse`
