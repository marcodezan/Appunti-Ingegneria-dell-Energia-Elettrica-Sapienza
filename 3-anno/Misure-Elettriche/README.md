# Misure Elettriche

Appunti del corso di Misure Elettriche.

[Appunti in PDF](appunti/appunti_misure_elettriche.pdf)

Gli appunti sono ricavati dal materiale del corso del Prof. Luca Podestà e condivisi con il suo consenso. Restano materiale non ufficiale. Alcune figure tratte da altre fonti sono state sostituite con disegni originali e schematici, non ufficiali, e la didascalia indica dove trovare gli originali.

## Domande d'esame

- [Domande d'esame con risposte](appunti/domande_esame.pdf)
- [Risposte sintetiche](appunti/domande_sintetiche.pdf)

Le risposte sono ricavate dal materiale del corso. I riquadri marroni contengono parti prese dalle risposte che circolano tra gli studenti e vanno studiati con cautela; i riquadri azzurri riportano contenuti trovati su internet: i dati di targa, da schede tecniche e guide di costruttori, e un chiarimento sulla linearità degli estensimetri.

### Sorgenti LaTeX

In `appunti/` si trovano `domande_esame.tex` e `domande_sintetiche.tex`, con le risposte divise nelle cartelle `domande/` e `sintetiche/`. I riquadri sui dati di targa, comuni ai due documenti, sono in `targa/`. Dalla cartella `appunti/` si compila in quest'ordine:

```
latexmk -pdf domande_esame.tex
latexmk -pdf domande_sintetiche.tex
```

Il file `main.aux` contiene solo le etichette degli appunti completi e serve ai rimandi: non va cancellato.
