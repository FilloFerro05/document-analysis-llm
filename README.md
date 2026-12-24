# 📑 Analisi Documentale con LLM

Prototipo in Python che **legge documenti aziendali eterogenei** (PDF, Word, e-mail, testo), li indicizza e genera **insight strutturati per area tematica** e un **memo per il consiglio di amministrazione**. È costruito con LangChain, FAISS e i modelli OpenAI (`gpt-4o-mini` e `text-embedding-3-small`).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FilloFerro05/analisi-documentale-llm/blob/main/src/Progetto_Analisi_Documentale_Clienti_con_LLM.ipynb)
---

## Il problema

In una società di consulenza ogni incarico di compliance arriva con centinaia di pagine: circolari di vigilanza, report finanziari periodici, verbali di comitato, scambi e-mail con il cliente. I consulenti le leggono una per una, evidenziano i punti rilevanti e li riportano a mano in un memo di sintesi. È un lavoro **lento, poco standardizzato e che dipende da chi lo fa**.

Questo prototipo automatizza la prima lettura: estrae scadenze, responsabili, obblighi, KPI, decisioni e rischi, collegando ogni informazione al passaggio del documento da cui proviene. Il consulente mantiene la responsabilità della revisione.

> Per motivi di riservatezza non si usano documenti reali: il notebook genera un **corpus fittizio ma verosimile** di 11 documenti, così i risultati sono replicabili da chiunque.

## Come funziona

1. **Creazione del corpus**: 11 documenti fittizi di una società finanziaria, in 4 formati (PDF, DOCX, EML, TXT), con alcuni casi di prova inseriti apposta (un valore scritto in modo ambiguo, un'incongruenza tra due documenti, tabelle, dati mancanti).
2. **Ingestion e normalizzazione**: un loader per ogni formato. Le tabelle Word vengono convertite in Markdown per non perdere il legame tra righe e colonne.
3. **Chunking**: confronto tra `CharacterTextSplitter` e `RecursiveCharacterTextSplitter` (chunk da 1000 caratteri, overlap 150).
4. **Embedding e indicizzazione**: `text-embedding-3-small` e vector store **FAISS**.
5. **Retrieval**: ricerca **MMR** (k = 5) con **filtro per area** sui metadati, così ogni analisi riceve solo i passaggi della sua area.
6. **Estrazione strutturata**: per ogni area (compliance, performance finanziaria, strategia, governance) il modello restituisce un output validato con **Pydantic**: insight, cifre, responsabili, scadenze, citazioni ai chunk, dati mancanti, dati ambigui e incongruenze.
7. **Memo per il consiglio**: generato a partire dagli insight strutturati, con KPI principali, priorità, decisioni richieste, rischi, opportunità e scadenze.
8. **Valutazione e controlli**: metriche di retrieval e controlli automatici sugli output.

### Perché LangChain

LangChain rende espliciti e sostituibili tutti i blocchi della pipeline (loader, splitter, embedding, vector store, retriever, LLM). Il modello è definito in un solo punto della configurazione: per usarne un altro (per esempio un modello Anthropic o un modello locale con Ollama) basta cambiare quella riga, senza riscrivere la pipeline.

## Risultati

Risultati dell'esecuzione salvata nel notebook (`gpt-4o-mini`, `temperature = 0`):

| Metrica | CharacterTextSplitter | RecursiveCharacterTextSplitter |
|---|---|---|
| Chunk nell'indice | 18 | 19 |
| Chunk oltre il limite di 1000 caratteri | 1 | 0 |
| Hit@5 (documento corretto tra i primi 5) | 100% | 100% |
| Evidenza@5 (chunk con la risposta tra i primi 5) | 90,9% | 90,9% |

- Il **retrieval** trova il documento corretto per tutte le 11 domande di test e il passaggio che contiene la risposta in 10 casi su 11. Sul retrieval le due strategie di chunking si equivalgono; quella ricorsiva è stata scelta perché non produce chunk oltre il limite.
- Le **tabelle Word** arrivano intatte e il **memo riporta le cifre**: per esempio crediti scaduti oltre 90 giorni a €0,72 mln (+50,0%) e ricavi Q1 a €12,4 mln (+8,1%).
- Due casi di prova **non vengono ancora superati**: il modello riporta il valore `1.2OO.OOO` senza segnalarlo come ambiguo e non rileva l'incongruenza tra il campione del 15% (circolare) e del 10% (policy interna). I controlli automatici lo mostrano in modo esplicito: sono il punto di partenza dei prossimi miglioramenti.

## Stack

- **Python**
- **LangChain** (`langchain-core`, `langchain-community`, `langchain-openai`, `langchain-text-splitters`)
- **OpenAI**: `gpt-4o-mini`, `text-embedding-3-small`
- **FAISS** (`faiss-cpu`)
- **Pydantic** per lo structured output
- **pypdf**, **python-docx**, **reportlab** per leggere e generare i documenti
- **pandas**

## Struttura

```text
analisi-documentale-llm/
├── src/
│   └── Progetto_Analisi_Documentale_Clienti_con_LLM.ipynb   # notebook del progetto
├── docs/
│   ├── DOCUMENTAZIONE_TECNICA.md   # scelte progettuali, pipeline, valutazione e limiti
│   └── GUIDA_CONFIGURAZIONE.md     # come eseguire il progetto su Colab o in locale
├── .gitignore
├── README.md
└── requirements.txt
```

## Come avviarlo

### Su Google Colab (consigliato)

1. Clicca sul pulsante **Open in Colab** in alto.
2. Quando la cella della sezione 2 lo chiede, incolla la tua API key di OpenAI nel campo nascosto.
3. Esegui tutte le celle con **Runtime → Esegui tutto**.

### In locale

```bash
git clone https://github.com/FilloFerro05/analisi-documentale-llm.git
cd analisi-documentale-llm
pip install -r requirements.txt
jupyter notebook src/Progetto_Analisi_Documentale_Clienti_con_LLM.ipynb
```

In locale va modificata la cartella di lavoro `BASE_DIR` nella sezione 2 del notebook (vedi la guida di configurazione).

## Documentazione

- [Documentazione tecnica](docs/DOCUMENTAZIONE_TECNICA.md): pipeline, motivazioni delle scelte, valutazione e limiti.
- [Guida alla configurazione](docs/GUIDA_CONFIGURAZIONE.md): requisiti, API key, esecuzione su Colab e in locale, come cambiare modello.

## Limiti noti

- Il corpus è **piccolo e fittizio**: nelle aree con pochi documenti il retriever filtrato restituisce quasi tutti i chunk dell'area.
- La valutazione usa **11 domande** scritte da chi ha costruito il sistema; per una validazione reale servirebbero 30-50 domande annotate da un esperto.
- Il **filtro per area** lavora a livello di documento: un documento che tratta più temi viene visto da una sola area.
- Il controllo delle citazioni verifica che il chunk esista, ma **non che ogni frase sia supportata** dal testo.
- Il modello non rileva ancora il **valore ambiguo** e l'**incongruenza tra documenti** inseriti come casi di prova.
- `PyPDFLoader` **non esegue OCR**: i PDF scansionati non vengono letti.
- FAISS **non gestisce utenti, ruoli e permessi**: in produzione servirebbe un vector database con controllo degli accessi per cliente.

---

Progetto realizzato da **Filippo** · GitHub: [@FilloFerro05](https://github.com/FilloFerro05)
