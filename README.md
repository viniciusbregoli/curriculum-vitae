# Curriculum vitae

| Language | Read the CV | LaTeX source |
| --- | --- | --- |
| English | [English PDF](cv_en.pdf) | [cv_en.tex](cv_en.tex) |
| Português (Brasil) | [PDF em português](cv_pt.pdf) | [cv_pt.tex](cv_pt.tex) |
| Deutsch | [Deutsche PDF](cv_de.pdf) | [cv_de.tex](cv_de.tex) |

## Requirements

- LaTeX distribution (e.g., TeX Live, MiKTeX)
- Required packages: `geometry`, `titlesec`, `enumitem`, `hyperref`, `xcolor`

On Arch Linux:
```bash
sudo pacman -S texlive
```

On Ubuntu/Debian:
```bash
sudo apt install texlive-latex-base texlive-latex-recommended texlive-fonts-recommended
```

## Building

Run the command for the language you want.
```bash
pdflatex cv_en.tex
pdflatex cv_pt.tex
pdflatex cv_de.tex
```

Compile all versions:
```bash
for f in cv_*.tex; do pdflatex "$f"; done
```

## Cleanup

Remove auxiliary files:
```bash
rm -f *.aux *.log *.out
```
