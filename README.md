This project implements an AI-driven research orchestration framework that generates analyst personas, conducts interviews, retrieves information from multiple sources, and synthesizes findings into a structured research report. It leverages LangGraph, LangChain, and LLMs with retrieval pipelines to automate knowledge exploration and reporting.

Features

Analyst Persona Generation – Automatically creates diverse analyst roles with unique perspectives.

Interview Subgraphs – Each analyst conducts Q&A sessions, driving research in parallel.

Retrieval-Augmented Generation (RAG) – Integrates web, Wikipedia, and arXiv search tools for evidence-based responses.

Report Synthesis – Aggregates introduction, sections, and conclusion into a final Markdown report.

Human-in-the-Loop – Optional feedback points for refining analysts or reports.

Stateful Orchestration – Built using LangGraph with MemorySaver for checkpointing and structured state management.
