# ============================================
# 11 — Customer Support AI
# Archivo: 11-customer-support-ai/README.md
# ============================================

# SupportMind AI — Customer Support Automation

Automates Tier-1 customer support with AI classification, auto-response
generation and intelligent escalation. Reduces escalation rate from 60% to 18%.

## Stack
Python · Claude API · FastAPI · Redis · SQLite · Docker · Hetzner VPS

## Setup
```bash
cp .env.example .env
docker-compose up -d
open http://localhost:8000
```

## Key Challenge
Race condition was sending one customer's data to another customer.
Fix: eliminated all shared mutable state — every request gets isolated context.

## Author
Daniel Cadena · AI Automation Developer · Medellín, Colombia
Open to Remote — US/EU · Danielcadena98@hotmail.com