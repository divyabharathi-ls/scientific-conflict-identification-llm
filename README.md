# Scientific Conflict Identification Using Large Language Models

## Overview

This project investigates the ability of Large Language Models (LLMs) to identify and analyse scientific conflicts between research papers.

The project evaluates three approaches:

1. Zero-shot prompting
2. Few-shot prompting
3. Retrieval-Augmented Generation (RAG)

## Objectives

- Identify conflicting findings between scientific research papers.
- Classify different types of scientific conflicts.
- Extract supporting evidence from research papers.
- Evaluate LLM predictions against manually prepared gold-standard labels.
- Compare the effectiveness of zero-shot, few-shot and RAG approaches.

## Methodology

The project uses manually selected research paper pairs and corresponding gold-standard annotations.

The LLM-generated outputs will be evaluated based on their ability to identify conflicts, classify conflict types and provide evidence-based explanations.

## Project Structure

- `data/` – Research papers and gold-standard labels.
- `notebooks/` – Experimental notebooks.
- `prompts/` – Prompt templates.
- `results/` – Model predictions and evaluation results.
- `reports/` – Research findings and final report.

## Experimental Approaches

- Zero-shot prompting
- Few-shot prompting
- Retrieval-Augmented Generation (RAG)

## Technologies

Python, Large Language Models, Natural Language Processing, Prompt Engineering and Retrieval-Augmented Generation.

## Status

Project setup and research paper selection completed. Experimental implementation is in progress.