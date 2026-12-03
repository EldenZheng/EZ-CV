# Elden Zheng CV and résumé

| Document | PDF | LaTeX source |
| --- | --- | --- |
| One-page software engineering résumé | [Download résumé](Elden-Zheng-Resume.pdf) | [Source](Elden-Zheng-Resume.tex) |
| Two-page professional CV | [Download CV](Elden-Zheng-CV.pdf) | [Source](Elden-Zheng-CV.tex) |

## Build locally

Both documents build independently with XeLaTeX and the Latin Modern Sans fonts included in a standard TeX distribution.

~~~powershell
xelatex -halt-on-error Elden-Zheng-Resume.tex
xelatex -halt-on-error Elden-Zheng-CV.tex
~~~

For Overleaf, upload the LaTeX source for either document and select XeLaTeX as the compiler.
