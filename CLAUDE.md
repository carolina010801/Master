# Temi per il concorso in magistratura

Questo ambiente serve esclusivamente alla redazione dei temi assegnati settimanalmente dal corso di preparazione al concorso in magistratura.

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

---

# Esercitazioni di inglese

Questo ambiente si usa anche per esercitarsi con l'inglese. Tutto il materiale sta nella cartella `inglese/`.

## Funzionamento

- Quando l'utente scrive "vai" (o simili), proporre un **nuovo quiz**: un testo con domande di comprensione, esercizi di grammatica, lessico, correzione di errori e una breve produzione scritta facoltativa.
- Il quiz si mostra in chat **senza soluzioni**; l'utente risponde in chat.
- Alle risposte dell'utente si mandano le **correzioni** con breve spiegazione (in italiano) di ogni errore, il punteggio, e si aggiorna `inglese/progressi.md`.
- Nel quiz successivo si **ripropongono le domande sbagliate** (riformulate o identiche) nella sezione "Ripasso", per verificare i miglioramenti. Un errore si toglie dalla lista "Da ripassare" solo dopo una risposta corretta al ripasso.
- **Livello**: si parte da B1 e si aumenta gradualmente (B1 → B1+ → B2 → B2+ → C1) quando i punteggi sono stabilmente sopra l'80%; se scendono sotto il 60% si consolida il livello attuale.
- **Formato (dal quiz 04, scelto dall'utente)**: quiz brevi (circa 30 domande), con **un solo argomento di grammatica** per quiz, preceduto da una breve spiegazione; esercizi graduati (prima scelta multipla, poi completamento, infine correzione di frasi); ripasso di 6–8 domande sui punti più importanti; testo breve (A2+/B1). Si aggiunge complessità un argomento alla volta quando i punteggi superano il 70–80%.
- I testi possono essere scritti ex novo o ispirati a materiale trovato online; non copiare testi protetti per intero.

## File

- `inglese/quiz/AAAA-MM-GG-quiz-NN-livello.md`: testo del quiz (senza soluzioni).
- `inglese/soluzioni/AAAA-MM-GG-quiz-NN-livello.md`: soluzioni, e dopo la correzione le risposte date dall'utente.
- `inglese/progressi.md`: storico dei punteggi, livello attuale ed errori da ripassare. Leggerlo **sempre** prima di preparare un nuovo quiz.
