# Corrective RAG (CRAG) Q&A for Google Cloud KMS Documentation

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/phylibuchner7/corrective-rag-google-cloud-kms/blob/main/crag_final_project.ipynb)

I built this system to answer questions about Google Cloud Key Management Service (Cloud KMS), using Google's own documentation. Before it answers, it checks whether the information it found is any good. If the documentation doesn't cover a question, it searches the web, and it says when it can't find an answer at all.

## Why I built it

Most AI assistants that answer from documents (called RAG systems, for retrieval-augmented generation) answer from whatever text they find, even when it's a poor match. The answer can sound confident and still be wrong. In security topics like key management, that's a real risk.

I've written documentation for cloud key management products, so I know the subject well enough to judge whether the answers are right.

## How it works

1. **Search** the documentation for the short pieces of text (chunks) closest to the question.
2. **Grade** each chunk: does it help answer the question?
3. **If the chunks don't clearly answer it, search again.** Reword the question and search a second time, using both meaning and exact keywords. Then grade the new chunks.
4. **Decide what to do:**
   - **CORRECT:** a chunk answers the question, so answer from the documentation.
   - **AMBIGUOUS:** the chunks only partly answer it, so answer from the documentation and add a web search.
   - **INCORRECT:** no chunk helps, so search the web instead, or say no answer was found.
5. **Trim** each useful chunk down to the sentences that actually help.
6. **Answer** with numbered references to the sources.

The design combines two descriptions of Corrective RAG. The research paper (Yan et al., 2024) grades the evidence, trims it, and falls back to a web search. Naresh B A's article "Beyond Vanilla RAG" describes CRAG as fixing the search itself, by rewriting the question and using keyword or hybrid search. I do both: the system searches the documentation again first, and goes to the web only if that still isn't enough.

**Built with:** Python, LangChain, LangGraph, LanceDB, and OpenAI models.

## What's in this project

```
corrective-rag-google-cloud-kms/
├── crag_final_project.ipynb   the notebook: everything runs from here
├── requirements.txt           the Python packages it needs
├── .env.example               a template for your OpenAI key
├── .gitignore                 keeps your key and other local files out of Git
├── README.md                  this file
└── data/
    └── cloud_kms_pdfs/        the Cloud KMS documentation pages, as PDFs
        └── sources.txt        where each page came from, and when it was saved
```

When the notebook runs, it also creates a `lancedb_data/` folder. This is the search database, and the notebook rebuilds it when needed.

## How to run it

You'll need Python 3.10 or newer and an OpenAI API key.

**On your own computer**

1. Open a terminal in this folder and set up the packages:

   ```
   python -m venv crag_env
   crag_env\Scripts\activate
   pip install -r requirements.txt
   pip install notebook
   ```

   On a Mac, use `source crag_env/bin/activate` for the second line.

2. Copy `.env.example` to a new file named `.env`, and paste your OpenAI key after `OPENAI_API_KEY=`.

3. Run `jupyter notebook`, open `crag_final_project.ipynb`, and run the cells from top to bottom.

**In Google Colab**

1. Click the **Open in Colab** button at the top of this page. Colab opens the notebook from GitHub.
2. Add your OpenAI key in Colab Secrets: click the key icon on the left, add a secret named `OPENAI_API_KEY`, paste your key as the value, and turn on **Notebook access**.
3. Run the cell under **Before you start: Google Colab setup** first. It downloads this project (the PDFs included) and installs the packages. Then run the rest of the cells from top to bottom.

Colab doesn't keep files between sessions, so the setup cell downloads the project again each time you start a new session.

## The documents

The system reads 12 pages from Google's public [Cloud KMS documentation](https://docs.cloud.google.com/kms/docs), saved as PDFs. They cover the main concepts: protection levels, key rotation, key states, customer-managed encryption keys (CMEK), Cloud External Key Manager (EKM), key import, and Autokey.

`data/cloud_kms_pdfs/sources.txt` lists each page, its link, and the date it was saved. Google updates these pages, so the date shows which version the system used.

To add a page, open it in Chrome, choose **Print > Save as PDF**, save it in `data/cloud_kms_pdfs`, and add it to `sources.txt`. Then set `REBUILD_INDEX = True` in the notebook's settings and run it again.

## Settings

All settings are in the notebook's first code cell.

| Setting | What it does |
|---|---|
| `CHAT_MODEL` | The OpenAI model that grades and answers. Any model with structured output works. |
| `USE_LOCAL_RETRY` | Set to `False` to skip the second search of the documentation. |
| `REFINE` | Set to `False` to skip trimming chunks down to useful sentences. |
| `USE_WEB_FALLBACK` | Set to `False` to never search the web. The system then says when it found no answer. |
| `REBUILD_INDEX` | Set to `True` after adding or removing PDFs, then back to `False`. |
| `TOP_K` | How many chunks are found and graded for each question. |

The web search uses Tavily if a `TAVILY_API_KEY` is set in `.env`. Otherwise it uses DuckDuckGo, which needs no key.

## Cost

With `gpt-4o-mini`, each question costs about a tenth to a fifth of a cent, depending on whether the second search runs. Creating the search database for these 12 pages costs well under a cent.

## How I test it

The notebook includes 20 test questions where the right result is known ahead of time:

- 12 that the documentation answers (expected: CORRECT)
- 4 that it only partly covers (expected: AMBIGUOUS)
- 4 that it doesn't cover (expected: INCORRECT)

It also compares the CRAG system with a basic RAG system on the same question.

## Results

I ran the 20 test questions using gpt-4o-mini.

17 of 20 questions (85%) took the path I expected:

| Expected result | Matched |
|---|---|
| CORRECT (the documentation answers it) | 12 of 12 |
| AMBIGUOUS (the documentation partly answers it) | 3 of 4 |
| INCORRECT (the documentation doesn't cover it) | 2 of 4 |

I also checked the answers. For the 12 questions the documentation covers, all 12 answers were correct and cited the right Cloud KMS page.

### The three misses

- **Rotating a key in Azure Key Vault** (expected INCORRECT, got AMBIGUOUS). The grader rated Google's key rotation pages as partly relevant. They cover the same task, but for a different product. The system still went to the web and returned the correct Azure steps.
- **PCI DSS requirements for card data** (expected INCORRECT, got AMBIGUOUS). The Cloud KMS key rotation page mentions PCI DSS, so a partial grade is reasonable. I designed this question to be borderline. The answer, drawn from web sources, was sound.
- **Moving keys from Azure Key Vault to Cloud KMS** (expected AMBIGUOUS, got INCORRECT). After the second search, none of the retrieved chunks covered key import, so all four were graded not relevant. The answer relied on a single web source. It said the keys can't be moved and left out that Cloud KMS can import a copy of a key. This was the weakest answer.

### What else I learned

- The second search works. For "Can I import a key into a Cloud External Key Manager key?", the first search only partly answered it. The second search, which adds keyword matching, found the exact sentence on the key import page.
- Results vary slightly from run to run. An earlier run scored 16 of 20 because the import question ended as AMBIGUOUS.

### Next improvements

- Tell the grader that a passage about a different product isn't relevant.
- Make sure migration questions retrieve the key import pages.

I didn't tune the system to these test questions, so the score reflects how it actually performs.

## Credits

- Documentation: Google Cloud, [Cloud Key Management Service documentation](https://docs.cloud.google.com/kms/docs), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Method: Yan et al., "Corrective Retrieval Augmented Generation," 2024.
- CRAG as fixing the search: Naresh B A, ["Beyond Vanilla RAG: The 7 Modern RAG Architectures Every AI Engineer Must Know"](https://medium.com/@phoenixarjun007/beyond-vanilla-rag-the-7-modern-rag-architectures-every-ai-engineer-must-know-af18679f5108), Medium.
- Hybrid retrieval and CRAG overview: Atlan, ["12 Advanced RAG Techniques"](https://atlan.com/know/advanced-rag-techniques/).

This is a personal project and isn't affiliated with or endorsed by Google.
