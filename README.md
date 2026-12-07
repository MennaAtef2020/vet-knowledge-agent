# Vet Knowledge Agent

A Telegram bot that answers veterinary questions from a set of PDF references, keeps a short
conversation memory, and can issue a PDF certificate on request.

![Demo](docs/vet-demo.gif)

![n8n workflow](docs/n8n-workflow.png)


It runs as three n8n workflows in Docker, with Google Gemini as the chat model and the embedding
model, and ngrok to expose the local n8n instance so Telegram can reach it. The bot is told to
answer only from the ingested documents and to cite the source file, rather than answering from
the model's own knowledge.

## What it does

- Answers questions from PDF documents placed in `docs/`, using retrieval over a vector store
  built from those files. If nothing relevant is retrieved, it replies that the answer is not in
  the available references instead of guessing.
- Ends answers with the name of the source file.
- Adds a "final decision belongs to the veterinarian" line to any answer about a dose, drug or
  treatment.
- Remembers the last 8 exchanges of each Telegram chat separately, keyed by chat id.
- Issues a one-page PDF certificate when the user asks for one. If the full name or the course
  title is missing, the agent asks for them first, then generates and sends the PDF.

## Repository layout

```
README.md                 this file
docker-compose.yml        n8n and ngrok services
.env.example              environment variables to copy into .env
.gitignore                ignores .env, *.env and the n8n data volume
workflows/
  A_rag_ingestion_gemini.json    builds the vector store from the PDFs
  B_chat_agent_gemini.json       Telegram agent: chat model, memory, retrieval tool, certificate tool
  C_certificate.json             builds and sends the certificate PDF
docs/
  FAO_Newcastle_disease_technology_review_2004.pdf    sample reference document
  README_PUT_PDFS_HERE.txt                            note on adding your own PDFs
test_questions.csv        20-question test template
```

## Architecture

```mermaid
flowchart LR
  subgraph A["Workflow A: ingestion, run by hand"]
    direction LR
    PDFS["docs/*.pdf"] --> READ["Read PDFs"]
    READ --> EXTRACT["Extract PDF Text"]
    EXTRACT --> STORE[("In-memory vector store<br/>key: vet_docs")]
    SPLIT["Text Splitter<br/>800 chars / 100 overlap"] --> LOADER["Data Loader"]
    LOADER --> STORE
    EMB1["Gemini embeddings"] --> STORE
  end

  subgraph B["Workflow B: Telegram agent, active"]
    direction LR
    TRIG["Telegram Trigger"] --> AGENT["AI Agent<br/>gemini-2.5-flash"]
    MEM["Window Memory<br/>8 exchanges per chat"] --> AGENT
    KB["Vet Knowledge Base<br/>retrieval tool, top 5"] --> AGENT
    EMB2["Gemini embeddings"] --> KB
    CERT["Certificate Tool"] --> AGENT
    AGENT --> REPLY["Send Reply"]
  end

  subgraph C["Workflow C: certificate"]
    direction LR
    START["Execute Workflow Trigger"] --> PDF["Build PDF"]
    PDF --> SEND["Send Certificate"]
    SEND --> RESULT["Return Result"]
  end

  STORE -.->|same key, same n8n process| KB
  CERT -.->|calls by workflow ID| START
  REPLY -.-> CHAT(["Telegram chat"])
  SEND -.-> CHAT
```

The only link between A and B is the vector store key `vet_docs` inside the running n8n process.
Nothing is written to disk, which is why A has to run again after a restart (see
[Design notes](#design-notes)).

## Workflows

### A: RAG ingestion (`workflows/A_rag_ingestion_gemini.json`)

| Node | Type | What it does |
|---|---|---|
| Manual Trigger | Manual Trigger | Starts the run by hand from the editor. |
| Read PDFs | Read/Write Files from Disk | Reads every file matching `/data/docs/*.pdf` inside the n8n container. |
| Extract PDF Text | Extract from File (PDF) | Converts each PDF to text in the `text` field. |
| Vector Store (Insert) | In-memory Vector Store, insert mode | Writes chunks into the store under key `vet_docs`. `clearStore` is enabled, so every run empties that key before inserting. |
| Data Loader | Default Data Loader | Turns the extracted text into documents and attaches the source file name as `source` metadata. |
| Text Splitter | Recursive Character Text Splitter | Splits at 800 characters with 100 characters of overlap. |
| Embeddings Gemini | Embeddings Google Gemini | `models/gemini-embedding-001`. Needs the Gemini credential. |

```
Manual Trigger -> Read PDFs -> Extract PDF Text -> Vector Store (Insert)
Text Splitter -> Data Loader -> Vector Store (Insert)        (document input)
Embeddings Gemini -> Vector Store (Insert)                   (embedding input)
```

`/data/docs` is the container path for the `docs/` folder, mounted in `docker-compose.yml` and
allowed by `N8N_RESTRICT_FILE_ACCESS_TO`. The glob is evaluated inside the container, so the path
in the node is not the same as the path on your machine.

### B: Chat agent (`workflows/B_chat_agent_gemini.json`)

| Node | Type | What it does |
|---|---|---|
| Telegram Trigger | Telegram Trigger | Listens for `message` updates. Needs the Telegram credential. |
| AI Agent | AI Agent (LangChain) | Runs the conversation. The user prompt is the incoming message text; the system message holds the answering rules. |
| Chat Model | Google Gemini Chat Model | `models/gemini-2.5-flash`, temperature 0.2. Needs the Gemini credential. |
| Window Memory | Window Buffer Memory | Session key is the Telegram chat id and the window is 8 exchanges, so each user gets their own short history. |
| Vet Knowledge Base | In-memory Vector Store, retrieve-as-tool | Exposed to the agent as the tool `vet_knowledge_base`, returns the top 5 chunks from key `vet_docs`. |
| Embeddings Gemini | Embeddings Google Gemini | `models/gemini-embedding-001`, used to embed the search query. Needs the Gemini credential. |
| Certificate Tool | Call n8n Workflow Tool | Exposed to the agent as `issue_certificate`. Takes `name`, `course` and `chat_id`; `name` and `course` come from the model through `$fromAI`, `chat_id` from the trigger. |
| Send Reply | Telegram | Sends the agent output back to the same chat. Needs the Telegram credential. |

```
Telegram Trigger -> AI Agent -> Send Reply
Chat Model, Window Memory, Vet Knowledge Base, Certificate Tool -> AI Agent   (model, memory, tools)
Embeddings Gemini -> Vet Knowledge Base                                       (embedding input)
```

The system message tells the agent to call `vet_knowledge_base` before answering any veterinary
question, to answer only from what it retrieves, to say the answer is not in the available
references when retrieval comes up empty, to cite the source file, to add the veterinarian
disclaimer for anything about doses or treatment, and to ask for a full name in English letters
before issuing a certificate. Replies are written in the language the user writes in, with the
source file name left as it appears in the document.

The Certificate Tool has an empty workflow selection in the exported file. After importing, open
the node and pick `C - Certificate` from the list.

### C: Certificate (`workflows/C_certificate.json`)

| Node | Type | What it does |
|---|---|---|
| Execute Workflow Trigger | Execute Workflow Trigger | Defines the inputs `name`, `course` and `chat_id`. This is what makes C callable as a tool. |
| Build PDF | Code | Writes a one-page A4 landscape PDF by hand, without a library: raw PDF objects, Helvetica-Bold, ASCII text only. Returns the file as binary under `data`. |
| Send Certificate | Telegram, send document | Sends the binary to `chat_id` with the caption "Your certificate". Needs the Telegram credential. |
| Return Result | Edit Fields | Returns `{ "result": "Certificate sent to the user." }` to the calling workflow. |

```
Execute Workflow Trigger -> Build PDF -> Send Certificate -> Return Result
```

`Build PDF` strips every character outside printable ASCII, which is why a name in Arabic script
comes out blank and the agent is told to ask for the name in English letters.

## Setup

You need Docker with Compose, a free ngrok account with a reserved static domain, a Telegram bot,
and a Gemini API key.

**1. Telegram bot.** Message `@BotFather` on Telegram, send `/newbot`, follow the prompts, and keep
the bot token it returns.

**2. Gemini API key.** Create a key in Google AI Studio.

**3. ngrok.** Copy the authtoken from the ngrok dashboard. Under Domains, reserve a free static
domain (for example `your-name.ngrok-free.app`). A static domain is needed because the Telegram
webhook has to keep the same public URL.

**4. Environment file.**

```bash
cp .env.example .env
# edit .env: set NGROK_AUTHTOKEN and NGROK_DOMAIN
docker compose up -d
```

`NGROK_DOMAIN` is the host only, with no `https://` and no trailing slash. `docker-compose.yml`
uses it for `WEBHOOK_URL` and `N8N_HOST`.

**5. First run.** Open http://localhost:5678 and create the owner account. This account is the only
login on the instance, so use a real password: the ngrok tunnel puts that same instance on a public
hostname.

**6. Credentials.** In n8n, open Credentials and create these two:

| Credential name | Type | Value | Bound in |
|---|---|---|---|
| Telegram account | Telegram API | bot token from BotFather | B: Telegram Trigger, B: Send Reply, C: Send Certificate |
| Google Gemini(PaLM) Api account | Google Gemini(PaLM) API | Gemini API key | A: Embeddings Gemini; B: Chat Model; B: Embeddings Gemini |

The exported workflow files have the credential names but no credential ids, so each node has to be
pointed at the account you create here.

**7. Import the workflows, in this order.**

1. `C_certificate.json`. Bind the Telegram credential on Send Certificate, then save.
2. `A_rag_ingestion_gemini.json`. Bind the Gemini credential on Embeddings Gemini, then save.
3. `B_chat_agent_gemini.json`. Bind Telegram on the trigger and Send Reply, and Gemini on Chat
   Model and Embeddings Gemini. In the Certificate Tool node, select the `C - Certificate` workflow
   from the list, then save.

C goes first so that B has something to select in the Certificate Tool.

**8. Load the documents.** Put your PDFs in `docs/` (the sample document is already there). Open
workflow A and click Execute workflow. The run reads every `*.pdf` in the folder, splits and embeds
it, and writes the result to the store under `vet_docs`. Check the execution output before moving
on: with several PDFs, confirm that each file came through as its own item and that the `source`
metadata names the right file.

**9. Activate B.** Turn on the Active toggle for workflow B, then send your bot a message.

## Testing

`test_questions.csv` is the test plan for the agent. It has 20 rows and seven columns:

| Column | What goes in it |
|---|---|
| `id` | row number |
| `type` | `in_docs`, `not_in_docs`, `off_topic` or `certificate` |
| `question` | the question to send the bot |
| `expected_answer` | what a correct answer should contain |
| `source_expected` | the file and page the answer should come from, or the expected refusal |
| `correct?` | `yes` or `no` once you have the answer |
| `hallucinated?` | `yes` or `no`: did it state something the documents do not support |

The mix is 10 answerable from the PDFs, 5 veterinary questions that are not in the PDFs (the bot
should say it cannot find them), 3 off-topic questions (it should decline and stay in its
veterinary scope) and 2 certificate requests, one with a name given and one without (it should ask
for the name). Rows 1 and 11 hold a note describing what to write; rows 16 to 20 hold example
questions. Everything else is empty.

Fill the sheet as you run the questions, then count the `correct?` and `hallucinated?` columns for
the summary. This repository does not include any filled-in results.

## Design notes

**Why an in-memory vector store.** It needs no extra service, no database and no additional
credential: the store lives inside the n8n process and both workflows reach it by the key
`vet_docs`. The cost is that it is process memory. Restart the container, or recreate it with
`docker compose up`, and the store is empty: the bot still answers, but retrieval returns nothing,
so answers degrade to "not found in the available references" until you run workflow A again. It
also means one n8n instance only, since a second instance or a queue-mode worker would not share
that memory. For anything long-lived, replace both Vector Store nodes with a database-backed store
(Postgres with pgvector, Qdrant, Pinecone) and point them at the same collection; the rest of the
workflows does not change. `clearStore` on the insert node means each ingestion run rebuilds the
key from scratch rather than adding duplicates.

**Chunking and retrieval.** 800 characters with 100 overlap keeps a dose table or a paragraph
mostly intact while keeping each retrieved chunk small enough that five of them fit comfortably in
the prompt. `topK` is 5, which is enough to cover a question that spans two sections without
filling the context.

**Why the certificate is a separate workflow.** It is called as a tool, so it needs its own entry
point and its own input schema; an Execute Workflow Trigger gives it both. Keeping it separate also
means it can be tested on its own from the n8n editor with three sample inputs, without going
through Telegram or the model, and it can be called from other workflows later. The PDF building
code stays out of the chat agent, which keeps the agent's execution log readable and stops a PDF
error from taking down the reply path.

**Temperature 0.2.** The task is extraction from documents, not writing, so the model is kept close
to deterministic. Memory is keyed by chat id and holds 8 exchanges, enough for a follow-up question
to make sense without carrying a whole session into every request.

## Limitations

- The workflows are included as designed. They have not been re-run end to end in this repository,
  and no screenshots, demo recording, accuracy figure or test result is included. Treat the JSON as
  a working design to verify on your own setup, not as a tested build.
- `test_questions.csv` is still an empty template. Filling it is the step that shows whether the
  agent stays grounded, and it has not been done.
- The vector store does not survive a container restart. Run workflow A after every restart, or
  move to a persistent store as described above.
- The certificate PDF supports printable ASCII only. Names in Arabic or any other non-Latin script
  are stripped to nothing, so the agent asks for the name in English letters.
- The Read PDFs node uses a glob over `/data/docs`. How many items it emits per run, and how the
  `source` metadata lines up when there are several files, depends on the n8n version. Check the
  first execution after adding files.
- The setup assumes a single n8n instance. Queue mode and multiple workers are not supported by the
  in-memory store.
- n8n itself is exposed through ngrok on a public hostname. Only the owner account protects it, so
  set a strong password.
- There is no license file. Add one if you want others to reuse the code.

## Troubleshooting

| Problem | Check |
|---|---|
| The bot does not reply | Workflow B must be Active, and `docker logs ngrok` should show the tunnel is up. |
| Telegram webhook error, or the webhook is not https | `NGROK_DOMAIN` in `.env` must match the reserved domain, then run `docker compose up -d` again. |
| It answers from its own knowledge | Workflow A has not run since the last restart. Run it again. |
| Read PDFs finds no files | The files must be in `docs/` with a lowercase `.pdf` extension. |
| The certificate name comes out blank | The name was not in Latin letters. The PDF builder keeps printable ASCII only. |
