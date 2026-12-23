# Hi, I'm Igor Vaz

I work inside the client's operation, understand the problem with the people who live it, and put the AI solution into production. I do this at [IAMV Consulting](https://lp.iamv-consulting.com.br).

## Projects

Four open case studies. Each one opens with a page that shows the problem, the solution and the measured results, and has a demo with recorded examples, no key needed. You can clone and adapt all of them.

- **[Metric Investigator](https://github.com/igorazevedo3/metric-investigator)**: an agent that finds why a business metric changed. 75 of 75 correct eval runs on synthetic data, vs. 54 for a single LLM call. [See the case](https://metric-investigator.vercel.app/en)
- **[AI Customer Support](https://github.com/igorazevedo3/case-ai-customer-support)**: one support agent built in three stages, from a basic demo to multi-agent with RAG and human approval. Correct answers went from 80% to 88% between the last two stages, on 25 cases. [See the case](https://case-ai-customer-support.vercel.app/en)
- **[eSocial Docs RAG](https://github.com/igorazevedo3/esocial-docs-rag)**: answers questions about a 435-page Brazilian government manual, with the quoted sentence and page. 38 of 48 correct in the final test, one short of the goal, and the evals show what to improve next. [See the case](https://esocial-docs-rag.streamlit.app/?lang=en)
- **[Contract Extractor](https://github.com/igorazevedo3/contract-extractor)**: reads service contracts in Brazilian Portuguese and returns 11 fields, each with the sentence that supports it. 99% of fields right on the contracts used to tune it, 85% on unseen ones: the held-out test showed what to fix. [See the case](https://contract-extractor-v1.streamlit.app/?lang=en)

**Stack:** Python, LangGraph, LangChain, FastAPI, Postgres/pgvector, Next.js, Streamlit

[LinkedIn](https://www.linkedin.com/in/igor-vaz/) · igorazevedo3@gmail.com
