# Website Chat + Booking Agent

> An AI chat widget that answers visitor questions from a website's own content and books appointments straight into Google Calendar.

**Status:** 🚧 Building in public (started Dec 2026). This README is the design. Code is added as each roadmap item works.

> **Background:** I built the first version of this agent during a Tech Innovation initiative at work. This repository is an independent rebuild from scratch — no company code, credentials or client data.

---

## The problem

Visitors ask the same questions (pricing, location, timings, services) and leave if nobody answers. Booking usually means a form, then a callback, then back-and-forth on time slots. Each step loses leads.

## My approach

- **Answers only from the site's own content (RAG).** The agent crawls the sitemap, indexes the pages, and answers with a link to the source page. If the answer isn't in the content, it says so and offers a human — it does not guess.
- **Booking as a tool call.** The LLM never writes to the calendar directly. It calls two small functions: `check_availability` and `book_slot`. My code validates every argument.
- **No double bookings.** Availability is checked again right before the event is created.
- **Lead capture.** Name, phone/email and the question are saved even if the visitor doesn't book.

## How it will work

```mermaid
flowchart LR
    V[Visitor] --> W[Chat widget<br/>JS embed]
    W --> API[FastAPI backend]
    API --> LLM[LLM with tools]
    LLM -->|answer| RAG[Retriever<br/>vector store of site pages]
    LLM -->|check_availability| FB[Google Calendar<br/>freebusy]
    LLM -->|book_slot| EV[Google Calendar<br/>create event]
    API --> L[(Leads table)]
```

## Key design decisions

| Decision | Why | Trade-off |
|---|---|---|
| Tool calling with strict schemas | The model can't invent a booking; my code enforces business hours and slot length | More code than a single prompt |
| Re-check free/busy before creating the event | Prevents two visitors getting the same slot | One extra API call |
| All times stored in Asia/Kolkata, shown in visitor's timezone | Timezone bugs are the most common booking bug | Needs careful tests |
| "I don't know" + human handoff | A wrong answer is worse than no answer | Some questions go to staff |

## Tech stack (planned)

Python 3.11 · FastAPI · OpenAI or Claude API (tool calling) · Chroma (pgvector later) · Google Calendar API · vanilla JS widget

## Planned structure

```
website-chat-booking-agent/
├── app/
│   ├── main.py           # FastAPI routes
│   ├── agent.py          # LLM + tool definitions
│   ├── rag/              # crawl sitemap, chunk, embed, retrieve
│   ├── calendar.py       # freebusy + create event
│   └── leads.py
├── widget/chat.js
└── tests/
```

## Roadmap

- [ ] Sitemap crawler + chunking + embeddings
- [ ] Chat endpoint with source-linked answers
- [ ] `check_availability` and `book_slot` tools
- [ ] Double-booking guard + timezone tests
- [ ] Embeddable JS widget
- [ ] Lead capture + email/WhatsApp notification
- [ ] Evaluated with [agent-eval-suite](https://github.com/NishantK11/agent-eval-suite)

## Author

Nishant — SEO / GEO & AI Search Strategist, building AI agents and automations.

## License

MIT — see [LICENSE](LICENSE).
