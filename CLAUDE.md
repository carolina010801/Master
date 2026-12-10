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

# Appunti di diritto amministrativo (manuale unico)

L'ambiente serve anche a raccogliere appunti di diritto amministrativo dettati da due manuali diversi (Clarich e Caringella) e a fonderli in un **manuale unico**. Non interessa distinguere da quale manuale provenga ogni parte: non va chiesto né indicato.

## Organizzazione

- `amministrativo/appunti/`: un file per argomento (`NN-argomento.md`, es. `03-provvedimento-amministrativo.md`), con gli appunti dettati e rielaborati secondo le regole sotto.
- `amministrativo/manuale-unico.md`: **file unico** finale, con indice iniziale e tutti i capitoli in sequenza. Si crea **solo alla fine**, quando richiesto espressamente.

## Flusso di lavoro

1. Ogni dettatura viene subito rielaborata e salvata nel file dell'argomento. Se l'argomento esiste già (ad esempio perché dettato dall'altro manuale), il nuovo dettato si **fonde** con quello esistente in un testo unico: non si aggiunge un nuovo paragrafo sullo stesso tema, ma si riscrive il paragrafo esistente integrando al punto giusto ciò che manca, senza ripetizioni.
2. **Dopo ogni dettatura si fa sempre un controllo di correttezza** del testo salvato: gli articoli di legge citati si verificano sul testo vigente (Normattiva, EUR-Lex) e si correggono direttamente nel testo; ciò che non si riesce a verificare e non è certo si toglie. In chat si riferisce brevemente cosa è stato corretto.
3. Dopo ogni dettatura e controllo si fa commit e push sul branch di lavoro, perché l'ambiente è temporaneo e ciò che non è caricato va perso.
4. Solo su richiesta finale si redige `amministrativo/manuale-unico.md`, riunendo tutti gli argomenti in ordine, con impaginazione e linguaggio uniformi.
5. Prima di consegnare il manuale unico si fa una **revisione completa di correttezza**, perché è il testo su cui si studierà:
   - ogni articolo di legge citato si controlla sul testo vigente (Normattiva, EUR-Lex), correggendo numeri, commi e contenuti e aggiornando le norme modificate o abrogate;
   - si controllano coerenza interna (stesse nozioni definite allo stesso modo in tutti i capitoli), assenza di ripetizioni tra capitoli e rinvii interni;
   - si eliminano le affermazioni su giurisprudenza e dottrina di cui non si è certi;
   - in chat si riferisce all'utente l'elenco delle modifiche sostanziali fatte in revisione e degli eventuali punti che non è stato possibile verificare.

## Regole per la dettatura

- Il dettato non si trascrive alla lettera: si **rielabora** in forma di appunto ordinato, mantenendone tutto il contenuto.
- Stile **sintetico ma completo**: nessun concetto del dettato va perso, ma si eliminano ridondanze, giri di parole e ripetizioni, anche rispetto a quanto già scritto in altri paragrafi o file (in tal caso si integra il punto già esistente o si rinvia ad esso).
- **Grammatica e sintassi** si correggono sempre dove opportuno (periodi spezzati, ripetizioni, costruzioni tipiche del parlato).
- **Correzioni sostanziali**: se il dettato contiene un errore o un'imprecisione (es. articolo sbagliato, norma abrogata o modificata, nozione inesatta), si corregge direttamente nel testo, **senza segnalarlo** (niente riquadri «Correzione» né riferimenti al dettato), ma solo se si è certi della correzione. In caso di dubbio non si inserisce l'affermazione dubbia nel testo e lo si dice all'utente in chat.
- Le aggiunte proprie (es. aggiornamenti normativi, esempi, estremi) si inseriscono direttamente nel testo, senza segnalarle, e solo se certe.
- Se due dettati sullo stesso argomento sono in contrasto (impostazione, tesi, classificazioni), si riportano entrambe le posizioni nel testo, in prosa (es. «secondo un'impostazione… secondo un'altra…»).

## Impaginazione e linguaggio (uniformi in tutti i file)

Ogni file segue sempre lo stesso schema:

```
# NN. Titolo dell'argomento

---

## 1. Titolo del paragrafo

### 1.1 Sottoparagrafo

Testo in prosa, paragrafi brevi.
```

- Titoli: `#` per l'argomento, `##` per i paragrafi numerati (1, 2, 3…), `###` per i sottoparagrafi (1.1, 1.2…). Non oltre il terzo livello.
- **Stile discorsivo da manuale, non schematico**: ogni capitolo ha pochi paragrafi ampi (indicativamente 4-6), di regola **senza sottoparagrafi**; il testo è in prosa continua, con passaggi logici tra un concetto e l'altro. Elenchi puntati, lettere (a, b, c) e titoletti in grassetto si evitano: classificazioni e tesi si espongono in prosa. I nuovi dettati si inseriscono nei paragrafi esistenti invece di aprirne di nuovi, salvo che l'argomento sia davvero autonomo.
- Ordine logico di ogni argomento: nozione, fondamento normativo, disciplina, questioni controverse, giurisprudenza.
- Prosa continua; elenchi puntati solo in via eccezionale, per enumerazioni lunghe di requisiti tassativi.
- **Grassetto** solo alla prima comparsa delle nozioni chiave e degli istituti; *corsivo* per le espressioni latine e straniere.
- Articoli citati sempre nella stessa forma: "art. 21-*octies*, comma 2, L. n. 241/1990"; "art. 34 c.p.a."; "art. 97 Cost.".
- Linguaggio tecnico-giuridico, registro uniforme e impersonale, terminologia costante (stesso istituto, stesso nome in tutti i file; sigle sciolte alla prima occorrenza: "pubblica amministrazione (p.a.)").
- **Nessun riquadro** (correzioni, dubbi, aggiunte): il testo deve essere pulito, come un manuale. Le segnalazioni si fanno solo in chat.
- Dottrina e giurisprudenza: si applicano le regole sulle fonti; i nomi degli autori vanno tra parentesi quadre. Gli articoli di legge si verificano, se possibile, sul testo vigente.
