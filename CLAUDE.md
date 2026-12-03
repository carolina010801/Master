# Temi per il concorso in magistratura

Questo ambiente serve alla redazione dei temi assegnati settimanalmente dal corso di preparazione al concorso in magistratura e, in aggiunta, alle esercitazioni di spagnolo (vedi sezione in fondo).

## Regola fondamentale sulle fonti

- Scrivere **solo ciò di cui si è certi**: dottrina, giurisprudenza e riferimenti normativi.
- Gli estremi delle sentenze (numero, data, sezione) si indicano **solo se si è sicuri**. Se il numero non è certo ma l'anno sì, si cita la pronuncia con l'anno (es. "le Sezioni Unite del 2020", "la giurisprudenza del 2020"). Se non è certo neanche l'anno, non si cita alcun estremo.
- Mai inventare o ricostruire a memoria estremi, nomi di autori o tesi dottrinali.
- Preferire la descrizione dell'orientamento ("secondo l'orientamento consolidato della giurisprudenza di legittimità…") alla citazione puntuale, quando quest'ultima non è certa.
- I testi normativi vanno citati in modo corretto e, se possibile, verificati su fonti ufficiali (es. Normattiva).

## Stile dei temi

- I temi sono destinati all'invio al corso e vanno scritti **come all'esame**.
- **Giurisprudenza**: si richiama in forma descrittiva, indicando al più l'anno della pronuncia (es. "le Sezioni Unite del 2020 hanno chiarito…"), secondo la regola sulle fonti.
- **Dottrina**: nel testo si cita solo come "dottrina" (es. "secondo una parte della dottrina…"), con il nome dell'autore tra parentesi quadre come promemoria per lo studio (es. "una parte della dottrina [Gazzoni]…"). Il nome si indica solo se è certo; in bella copia non va ricopiato.
- Gli articoli di legge si citano normalmente.
- **Lunghezza**: circa 6 pagine (indicativamente 2.000–2.500 parole), salvo diversa indicazione per la singola traccia.
- I temi servono anche per lo studio: devono essere completi e accurati nel contenuto, pur senza citazioni puntuali.

## Organizzazione dei file

- Un file Markdown per tema, in una cartella per materia: `civile/`, `penale/`, `amministrativo/`.
- Nome file: `AAAA-MM-GG-titolo-breve.md`, con la traccia riportata in testa.

## Esercitazioni di spagnolo

Quando l'utente scrive "vai" (o chiede un quiz di spagnolo):

1. Leggere `spagnolo/PROGRESSI.md` e l'ultimo quiz in `spagnolo/`.
2. Proporre un nuovo quiz (file `spagnolo/AAAA-MM-GG-quiz-NN.md`): testo B2/C1 originale o tratto da fonti indicate, con comprensione del testo, grammatica, lessico, riformulazione e breve produzione scritta.
3. Aumentare gradualmente la difficoltà rispetto al quiz precedente.
4. Inserire una sezione **"Ripasso"** con le domande (o varianti) su cui l'utente ha sbagliato, prese da "Errori da riproporre".
5. Quando l'utente risponde: correggere punto per punto con spiegazione in italiano, dare un punteggio, aggiungere le soluzioni in fondo al file del quiz e aggiornare `PROGRESSI.md` (storico ed errori).
6. Fare commit e push dopo ogni quiz e ogni correzione, così i progressi restano salvati tra una sessione e l'altra.
