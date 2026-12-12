# Sivakumar Jegatheesan

I’m an AI and backend engineer in Boston. I build Python services that connect language models to tools, and I test what happens when those tools fail.

I'm completing an M.S. in Information Technology at UMass Boston in May 2027 and looking for AI engineering roles starting in June 2027.

**[Portfolio](https://siva-jega.github.io/portfolio/)** · [LinkedIn](https://www.linkedin.com/in/siva-jega/) · [GitHub projects](https://github.com/siva-jega?tab=repositories)

## Try two projects in your browser

- **[JobFit AI](https://siva-jega.github.io/portfolio/demos/jobfit.html)** — Compare four jobs with eight synthetic résumés. See which skills count, which earn partial credit and which are missing.
- **[CV Parser](https://siva-jega.github.io/portfolio/demos/skills.html)** — Edit a sample and watch the parser group skills by category. Text stays in your browser.

## Engineering work

| Project | What I built | Where to look |
| --- | --- | --- |
| [E-commerce support agent](https://github.com/siva-jega/langgraph-agent-backend) | A LangGraph agent that retrieves store policies, looks up orders and pauses for approval before opening a ticket. | [Architecture](https://github.com/siva-jega/langgraph-agent-backend/blob/main/docs/architecture.md) |
| [JobFit AI](https://github.com/siva-jega/jobfit-ai) | A résumé matcher with a CLI, FastAPI service and MCP server. Skill extraction reached 0.864 F1 versus a 0.615 dictionary baseline on 30 synthetic holdout documents. | [Evaluation results](https://github.com/siva-jega/jobfit-ai/blob/main/evals/results/latest.md) |
| [Event processing](https://github.com/siva-jega/event_processing) | A Kafka pipeline that deduplicates PostgreSQL writes and waits for durable delivery before committing offsets. | [Failure tests](https://github.com/siva-jega/event_processing/blob/main/event_consumer/tests/test_delivery.py) |
| [CV Parser](https://github.com/siva-jega/cv_parser) | A Python library, CLI and API for extracting skills from PDF, DOCX, TXT and RTF documents using an indexed taxonomy. | [Reproducible benchmark](https://github.com/siva-jega/cv_parser#reproduce-the-benchmark) |
| [Audio chatbot](https://github.com/siva-jega/audio_chatbot) | A voice interface using Whisper and TinyLlama that runs locally after model download. | [Audio conversion tests](https://github.com/siva-jega/audio_chatbot/blob/main/tests/test_audio_conversion.py) |
