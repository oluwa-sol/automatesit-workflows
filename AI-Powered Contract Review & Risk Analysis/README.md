## Upload any contract as a PDF and get a lawyer-style risk brief back in under a minute.
## 20 nodes. 1 RAG pipeline. Every finding traced to a real clause.

## THE PROBLEM

Most people sign contracts they have not read.

Not out of carelessness. A commercial agreement runs 40 pages of dense drafting, a lawyer costs money per hour, and the contract in front of you is routine enough that paying for a full review feels absurd. So you scroll to the bottom and click accept.

- Freelancers accepting client agreements with IP clauses they never checked
- Small business owners signing leases with auto-renewal buried on page 30
- Anyone agreeing to terms that grant perpetual, irrevocable rights they cannot revoke
- No affordable way to get a second opinion on a routine document
- Generic AI summaries that paraphrase the contract instead of flagging what is dangerous in it
- No record of what a contract actually said once it is signed and filed

## THE SOLUTION

Built a document analysis pipeline that reads the contract first, then answers a fixed set of legal questions against what it actually found in the text. Findings are grounded in retrieved clause text rather than generated from the model's general knowledge, so every flag points at real words in the document.

### Stage 1 - Upload & Extraction

A webhook receives the PDF and immediately creates a database record, returning the contract ID straight away so the frontend can start polling while the rest of the pipeline runs.

The file is stored in Supabase Storage and the text is extracted from the PDF.

### Stage 2 - Chunking & Embedding

Extracted text is normalised and split into 800-word chunks with 150 words of overlap, so clauses that straddle a boundary are not cut in half.

Each chunk is embedded with OpenAI text-embedding-3-small and written to Supabase pgvector as a 1536-dimension vector.

### Stage 3 - Retrieval

Eight standard contract questions are embedded and matched against the stored chunks by cosine similarity: termination and notice, payment terms, IP ownership, liability and indemnification, confidentiality, dispute resolution and governing law, non-compete restrictions, and renewal terms.

Top matches per question are deduplicated, ranked by similarity, and capped at 20 chunks. On a 45-page agreement this discards roughly a third of the document as irrelevant to the questions being asked.

### Stage 4 - Analysis

Claude receives only the retrieved excerpts and returns strict JSON: risk flags with confidence scores, the clause each flag came from, key commercial terms, questions to ask before signing, and standard clauses that are missing entirely.

Confidence is banded deliberately. Explicit contract language scores 0.9 and above, implied terms 0.7 to 0.8, inferences 0.5 to 0.6, and anything below that is omitted rather than guessed.

### Stage 5 - Delivery

Results are written back to Supabase and the contract is marked complete.

An HTML brief with the top findings is emailed to the uploader, carrying a permalink to the full analysis. Every analysis has its own durable URL, so it survives a refresh and can be forwarded to a co-founder or to an actual lawyer with the concerning clauses already identified.

## TOOLS USED

- n8n - Workflow orchestration across all 20 nodes
- OpenAI text-embedding-3-small - Chunk and question embeddings, 1536 dimensions
- Claude (claude-sonnet-5) - Contract analysis and structured JSON extraction
- Supabase Postgres - Contract records, chunks, and results
- Supabase pgvector - Vector storage and cosine similarity search
- Supabase Storage - Original PDF retention
- Gmail - Automated delivery of the risk brief
- Vercel - Frontend hosting

## THE RESULTS

Contract review time: Hours of reading → Under a minute

Every risk flag traced to a quoted clause, not paraphrased

Confidence scores banded so weak inferences are dropped rather than guessed

Tested on a 45-page commercial agreement: 20,503 words, 32 chunks, 20 retained

Content-hash caching returns an identical document instantly at zero API cost

Results delivered by email and permanently reachable by permalink

Runs end to end with no manual step between upload and delivered brief

## NOTES

`index.html` is the frontend. Configuration values (webhook URL, Supabase project URL, anon key) are replaced with placeholders. The live deployment holds the real values.

This tool produces a risk brief, not legal advice. It is built for triage before legal review, not as a replacement for it.
