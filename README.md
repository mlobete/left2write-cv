# Left2Write-CV

## Compile

### Overleaf

Figure it out

### Locally

Install a LaTeX distro and latexmk, then run
```bash
latexmk -pdf template.tex
```

or
```bash
pdflatex template.tex
```

## Clean up

Remove auxiliary files:
```bash
latexmk -c template.tex
```