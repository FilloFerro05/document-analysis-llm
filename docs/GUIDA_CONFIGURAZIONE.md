# Guida alla configurazione

Questa guida spiega come eseguire il progetto su Google Colab o in locale e come cambiare i parametri principali.

## Requisiti

- Una **API key di OpenAI** con credito disponibile. Il notebook usa `gpt-4o-mini` e `text-embedding-3-small`: un'esecuzione completa costa pochi centesimi.
- Per l'esecuzione locale: **Python 3.10 o superiore** e Jupyter.

## Opzione 1 - Google Colab (consigliata)

1. Apri il notebook con il pulsante **Open in Colab** nel [README](../README.md).
2. Quando la cella della sezione 2 lo chiede, incolla la tua API key nel campo nascosto.
3. Esegui tutte le celle con **Runtime → Esegui tutto**.

La chiave non viene mai salvata nel notebook: viene letta con `getpass` e resta solo nella sessione di Colab.

L'installazione delle librerie può mostrare un avviso di conflitto tra `pandas` e `google-colab`: non blocca l'esecuzione del notebook.

## Opzione 2 - In locale

```bash
git clone https://github.com/FilloFerro05/analisi-documentale-llm.git
cd analisi-documentale-llm

# ambiente virtuale (consigliato)
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

Imposta la API key come variabile d'ambiente, così il notebook non la chiede:

```bash
# Windows (PowerShell)
$env:OPENAI_API_KEY="la-tua-chiave"
# macOS / Linux
export OPENAI_API_KEY="la-tua-chiave"
```

Prima di eseguire il notebook, nella sezione 2 cambia la cartella di lavoro, che di default punta alla cartella `/content` di Colab:

```python
BASE_DIR = Path("prototipo_llm_documentale")
```

Poi avvia Jupyter:

```bash
jupyter notebook src/Progetto_Analisi_Documentale_Clienti_con_LLM.ipynb
```

Puoi saltare la prima cella (`!pip install ...`), perché le librerie sono già installate da `requirements.txt`. L'ultima cella, che aggiunge il notebook all'archivio `.zip`, serve solo per la consegna del corso e su GitHub non è necessaria.

## Parametri principali

| Parametro | Dove | Valore | Effetto |
|---|---|---|---|
| `LLM_MODEL` | Sezione 2 | `gpt-4o-mini` | Modello che estrae gli insight e scrive il memo |
| `temperature` | Sezione 2 | `0` | Risposte il più possibile stabili tra un'esecuzione e l'altra |
| `EMBEDDING_MODEL` | Sezione 2 | `text-embedding-3-small` | Modello che trasforma testi e query in vettori |
| `chunk_size` / `chunk_overlap` | Sezione 5 | `1000` / `150` | Dimensione dei chunk e sovrapposizione tra chunk consecutivi |
| `k` | Sezione 5 | `5` | Chunk restituiti per ogni query |
| `fetch_k` | Sezione 5 | `15` | Candidati esaminati da MMR (per il retriever filtrato: tutti i chunk) |
| `lambda_mult` | Sezione 5 | `0.65` | Equilibrio tra pertinenza (1) e diversità (0) |

## Cambiare modello

La pipeline usa solo `invoke` e `with_structured_output`, che sono comuni a tutti i modelli chat di LangChain. Per cambiare modello:

- **un altro modello OpenAI**: modifica `LLM_MODEL` (per esempio `"gpt-4o"`);
- **un altro provider**: installa il pacchetto del provider e sostituisci `ChatOpenAI`. Esempio con Anthropic:

```python
# pip install langchain-anthropic
from langchain_anthropic import ChatAnthropic

llm = ChatAnthropic(model="nome-del-modello", max_retries=2, temperature=0)
```

Anche gli embedding si possono sostituire, per esempio con `OllamaEmbeddings` per un modello locale. In questo caso l'indice FAISS va ricostruito, perché vettori di modelli diversi non sono compatibili.

## File prodotti

Il notebook crea la cartella `prototipo_llm_documentale/` con:

| Percorso | Contenuto |
|---|---|
| `corpus/` | Gli 11 documenti fittizi e `manifest.json` |
| `faiss_index/` | L'indice vettoriale salvato su disco |
| `outputs/analisi_<area>.json` | Insight strutturati per ciascuna area |
| `outputs/memo_consiglio.json` | Memo per il consiglio |
| `outputs/valutazione_retrieval.csv` | Risultati delle domande di test |
| `outputs/confronto_chunking_retrieval.csv` | Confronto tra le due strategie di chunking |
| `README_PROGETTO.md` | Documentazione generata dal notebook |

Questi file vengono rigenerati a ogni esecuzione, quindi sono esclusi da Git tramite `.gitignore`.

## Problemi comuni

| Problema | Soluzione |
|---|---|
| `AuthenticationError` | La API key è errata o scaduta: generane una nuova dalla dashboard di OpenAI |
| `RateLimitError` o `insufficient_quota` | Credito esaurito o troppe richieste: controlla il piano OpenAI e riprova |
| `Il modello ha prodotto citazioni non presenti nel contesto` | Il modello ha inventato un `chunk_id`: riesegui la cella dell'analisi |
| Permesso negato su `/content` in locale | Cambia `BASE_DIR` come indicato sopra |
