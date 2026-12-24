# Documentazione tecnica

Questo documento descrive la pipeline del progetto, le motivazioni delle scelte, come è stata fatta la valutazione e quali sono i limiti attuali. Il codice completo è nel notebook [`src/Progetto_Analisi_Documentale_Clienti_con_LLM.ipynb`](../src/Progetto_Analisi_Documentale_Clienti_con_LLM.ipynb).

## 1. Obiettivo

Costruire un prototipo funzionante di analisi documentale basato su LLM che:

1. acquisisca documenti in formati diversi (PDF, Word, e-mail, testo);
2. normalizzi i contenuti e li divida in chunk;
3. li indicizzi con embedding vettoriali;
4. recuperi i passaggi rilevanti per ciascuna area tematica;
5. estragga insight strutturati e verificabili;
6. generi un memo di sintesi per il consiglio di un cliente.

Il modello sottostante deve poter essere sostituito senza riscrivere la pipeline.

## 2. Corpus

Per motivi di riservatezza non si usano documenti reali. Il notebook genera 11 documenti fittizi di una società finanziaria ("Aurora Servizi Finanziari S.p.A."), almeno due per area:

| Area | Documento | Formato |
|---|---|---|
| Compliance | Circolare di vigilanza n. 07/2026 | PDF (2 pagine) |
| Compliance | Policy antiriciclaggio v3 (documento lungo, con tabella) | DOCX |
| Compliance | E-mail della Compliance con il primo report KYC | EML |
| Performance finanziaria | Report finanziario Q1 2026 (con tabella KPI) | DOCX |
| Performance finanziaria | Nota del CFO sul budget 2026 | TXT |
| Strategia | Piano strategico 2026-2028 (documento lungo) | PDF (3 pagine) |
| Strategia | Verbale del Comitato Strategico | TXT |
| Strategia | E-mail sul piano di espansione | EML |
| Governance | Verbale del Comitato Rischi | TXT |
| Governance | Verbale del CdA (con tabella delle delibere) | DOCX |
| Governance | E-mail di Internal Audit | EML |

Un file `manifest.json` assegna a ogni documento tipo, data e area: questi metadati seguono i chunk lungo tutta la pipeline.

### Casi di prova inseriti nel corpus

| Caso | Dove si trova | Cosa ci si aspetta |
|---|---|---|
| Valore sporco `1.2OO.OOO` (lettere O al posto degli zeri) | E-mail sul piano di espansione | Il modello lo segnala tra i dati ambigui senza correggerlo |
| Incongruenza 15% / 10% sul campione di controllo | Circolare e policy antiriciclaggio | Il modello la segnala tra le incongruenze |
| Tabella KPI | Report finanziario DOCX | La riga dei crediti scaduti arriva intatta e le cifre finiscono nel memo |
| Paragrafo lungo senza a capo | Policy antiriciclaggio | Mette in difficoltà lo splitter che divide solo sulle righe |
| Dati mancanti | Nota CFO, verbali | Il contributo ai ricavi dei nuovi presidi non è stimato |

## 3. Ingestion e normalizzazione

| Formato | Loader | Note |
|---|---|---|
| PDF | `PyPDFLoader` | Un documento per pagina, con il numero di pagina nei metadati |
| DOCX | `load_docx` (python-docx) | Paragrafi e tabelle nell'ordine originale; tabelle convertite in Markdown |
| EML | `load_eml` (libreria `email`) | Intestazioni (oggetto, mittente, destinatario, data) + corpo |
| TXT | `load_txt` | Lettura UTF-8 |

**Perché un loader DOCX dedicato.** `Docx2txtLoader` scriveva ogni cella delle tabelle su una riga separata, quindi un valore come `€0,72 mln` perdeva il collegamento con l'indicatore e con il periodo. Con la conversione in Markdown la riga resta intera:

```text
| Crediti scaduti oltre 90 giorni | €0,72 mln | €0,48 mln | +50,0% |
```

**Pulizia conservativa.** La funzione `clean_text` riduce spazi e righe vuote ma non modifica numeri e parole: correggere un valore sporco in questa fase nasconderebbe il problema a valle.

## 4. Chunking

Sono state confrontate due strategie con gli stessi parametri (`chunk_size = 1000`, `chunk_overlap = 150`):

- `CharacterTextSplitter`, che divide solo sugli a capo;
- `RecursiveCharacterTextSplitter`, che prova nell'ordine paragrafi, righe, frasi, parti di frase, parole e caratteri.

| Strategia | Chunk | Media caratteri | Massimo | Oltre il limite |
|---|---|---|---|---|
| CharacterTextSplitter | 18 | 729,5 | 1343 | 1 |
| RecursiveCharacterTextSplitter | 19 | 694,3 | 987 | 0 |

Lo splitter semplice non riesce a dividere il paragrafo lungo della policy e produce un chunk da 1343 caratteri. Sul retrieval (sezione 7) le due strategie danno gli stessi risultati; la ricorsiva è stata scelta perché rispetta sempre il limite e taglia preferibilmente a fine frase.

Ogni chunk riceve un identificatore stabile (`REC-0000`, `REC-0001`, ...) usato nelle citazioni.

## 5. Embedding, vector store e retrieval

- **Embedding**: `text-embedding-3-small`.
- **Vector store**: FAISS, locale e leggero, adatto a un prototipo riproducibile. L'indice viene salvato su disco.
- **Retrieval**: MMR (*Maximal Marginal Relevance*) con `k = 5`, `fetch_k = 15`, `lambda_mult = 0,65`. MMR bilancia pertinenza e diversità ed evita di restituire chunk quasi identici.
- **Filtro per area**: `get_area_retriever(area)` usa il metadato `area` come filtro. Senza filtro, la ricerca "compliance" restituiva anche verbali e report, e gli stessi fatti tornavano sotto aree diverse. Per il retriever filtrato `fetch_k` è pari al numero totale di chunk, perché FAISS applica il filtro dopo la ricerca.

## 6. Estrazione strutturata e memo

### Schema

L'output del modello è vincolato a modelli Pydantic tramite `with_structured_output`, quindi è sempre validabile, esportabile in JSON e confrontabile tra esecuzioni.

`Insight`: titolo, area, fatto estratto, **valori numerici** (cifre copiate esattamente dal testo), rilevanza per il cliente, classificazione (rischio, opportunità, obbligo, decisione, informazione), azione suggerita, responsabile, scadenza, confidenza, citazioni.

`AreaAnalysis`: area, sintesi, insight, dati mancanti, dati ambigui, **incongruenze**.

`BoardMemo`: executive summary, **KPI principali**, priorità immediate, decisioni richieste, rischi, opportunità, scadenze, verifiche necessarie, limiti dell'analisi.

### Prompt

Il prompt di estrazione impone regole esplicite:

1. usare solo il contesto fornito, senza conoscenze esterne;
2. non inventare fatti, date, responsabili o cifre e usare `non_disponibile` quando un dato manca;
3. non correggere i valori ambigui ma inserirli nei dati ambigui;
4. distinguere il fatto, la sua rilevanza e l'azione suggerita;
5. citare almeno un `chunk_id`, solo tra quelli presenti nel contesto;
6. non presentare come approvata un'azione che il documento non dice approvata;
7. copiare le cifre senza arrotondarle;
8. segnalare le incongruenze tra documenti senza decidere quale valore sia corretto;
9. leggere insieme intestazioni e righe delle tabelle Markdown.

Il prompt del memo usa solo le analisi strutturate (non i documenti grezzi), chiede di riportare sempre le cifre con il confronto disponibile e di distinguere le decisioni già prese da quelle ancora richieste.

### Validazione

Dopo ogni estrazione il codice verifica che ogni insight abbia almeno una citazione e che ogni `chunk_id` citato sia tra quelli effettivamente recuperati. Se il modello inventa un ID, l'esecuzione si ferma con un errore esplicito.

### Modello

Il modello è `gpt-4o-mini` con `temperature = 0`, una buona scelta per lo structured output a costi contenuti. Per sostituirlo basta cambiare `LLM_MODEL`, oppure sostituire `ChatOpenAI` con un'altra classe chat di LangChain (per esempio `ChatAnthropic` o `ChatOllama`).

## 7. Valutazione

### Retrieval

11 domande, una per documento, ciascuna con il documento atteso e un'**evidenza testuale** che contiene la risposta.

- **Hit@5**: il documento atteso è tra i primi 5 risultati.
- **Evidenza@5**: tra i primi 5 risultati c'è un chunk del documento atteso che contiene davvero la risposta. È un criterio più severo, perché il documento giusto può essere recuperato con il chunk sbagliato.

| Strategia | Chunk | Hit@5 | Evidenza@5 |
|---|---|---|---|
| CharacterTextSplitter | 18 | 100% | 90,9% |
| RecursiveCharacterTextSplitter | 19 | 100% | 90,9% |

Nella prima versione del progetto l'indice conteneva 5 chunk e il retriever ne restituiva 5: l'Hit@5 era sempre del 100% e non misurava niente. Ora l'indice contiene 19 chunk e il criterio sull'evidenza permette di distinguere un recupero corretto da uno solo apparente.

### Controlli sugli output

| Controllo | Esito nell'esecuzione salvata |
|---|---|
| Ogni area ha almeno un insight | ✅ |
| Ogni insight ha almeno una citazione valida | ✅ |
| Il memo riporta le cifre dei crediti scaduti | ✅ |
| Il valore `1.2OO.OOO` è segnalato come ambiguo | ❌ |
| L'incongruenza 15% / 10% è riconosciuta | ❌ |

I due controlli non superati sono il risultato più utile della valutazione: mostrano che il modello copia il valore sporco tra i valori numerici senza segnalarlo, e che la policy interna non arriva nel contesto della compliance insieme alla circolare, oppure non viene confrontata con essa.

## 8. Limiti

1. Il corpus è piccolo e fittizio: nelle aree con pochi documenti il retriever filtrato restituisce quasi tutti i chunk dell'area, e la selezione la fa soprattutto il filtro.
2. La valutazione usa 11 domande scritte da chi ha costruito il sistema. Per una validazione reale servirebbero 30-50 domande annotate da un esperto e metriche come Recall@k, accuratezza dei campi estratti, fedeltà delle citazioni e tasso di affermazioni non supportate.
3. Il filtro per area lavora a livello di documento: un documento che tratta più temi viene visto da una sola area.
4. Il controllo delle citazioni verifica che il chunk esista, ma non che ogni frase sia supportata dal testo.
5. `PyPDFLoader` non esegue OCR sui PDF scansionati.
6. FAISS non gestisce nativamente utenti, ruoli e permessi.
7. Il modello non è deterministico in senso stretto: anche con `temperature = 0` due esecuzioni possono differire.

## 9. Possibili sviluppi

- Una seconda passata dedicata a dati ambigui e incongruenze, con un prompt specifico e i chunk di più aree.
- Classificazione dell'area a livello di chunk invece che di documento.
- Un controllo di supporto per ogni insight (parole e cifre del fatto estratto presenti nei chunk citati) o un secondo modello giudice.
- Un set di valutazione annotato da esperti del dominio.
- OCR per i PDF scansionati e un vector database con controllo degli accessi per cliente (per esempio pgvector, Qdrant o Chroma).

## 10. Valore per la società di consulenza

Il sistema riduce il tempo dedicato alla prima lettura e rende standard il formato della sintesi. Gli insight con più valore per un partner che prepara un memo per il consiglio sono:

- le **scadenze con il relativo responsabile** (revisione KYC entro il 30 giugno 2026, piano di rientro dei crediti entro il 31 luglio 2026);
- i **KPI in deterioramento con le cifre** (crediti scaduti oltre 90 giorni a €0,72 mln, +50,0%);
- le **decisioni ancora aperte** (nomina del responsabile unico rinviata, revisione del budget senza data);
- le **incongruenze tra documenti e i dati da verificare**, che sono anche il punto su cui il prototipo deve ancora migliorare.

Il consulente mantiene la responsabilità della revisione e può concentrarsi sulle implicazioni e sulle decisioni da presentare al consiglio.
