# LocalLLM Lab

Self-hosted large language model experimentation project.

## About

I'm a BS student and I wanted to actually understand how LLMs get deployed and run instead of just using ChatGPT or other hosted tools. This repo is where I'm documenting the process of setting up my own server, running open-source models on it, and experimenting with things like quantization and fine-tuning.

## Goals

- Run open-source LLMs (Llama, Mistral) locally using Ollama or llama.cpp
- Compare quantization levels (4-bit, 5-bit, 8-bit) and see how they affect speed and quality
- Understand the memory and CPU tradeoffs of running 7B vs 13B models
- Try prompt engineering and compare outputs across models
- Eventually try basic fine-tuning / LoRA on a small dataset
- Write up what I learn so other students can use it too

## Tech stack

- Inference: Ollama / llama.cpp
- OS: Ubuntu 22.04 LTS
- Models: starting with Llama 3 8B and Mistral 7B, quantized
- Python for benchmarking and logging results

## Roadmap

- Set up server and base OS
- Install and configure Ollama / llama.cpp
- Get first model running (Llama 3 8B, 4-bit) and confirm inference works
- Benchmark speed and memory usage across quantization levels
- Write up findings in /notes
- Try a second model (Mistral 7B) and compare
- Try LoRA fine-tuning on a small dataset
- Write a final summary of what I learned

## Status

Just getting started, setting up the server first.

## Why I'm doing this

I want real hands-on experience with ML infrastructure and deployment, not just calling an API. Keeping this repo updated as I go so I have a record of what worked and what didn't.
