# Security Policy

## Supported Versions

This repository is an earlier (`2026-08-21`) snapshot of the AI 1-to-1 Interview platform. Active development and security patches happen in `rohith45637/ai-1-to-1-interview`.

## Reporting a Vulnerability

- **Contact:** `rohiithsaravanakumar@gmail.com`
- **Subject Prefix:** `[SECURITY] ai-interview`
- **Include:** Steps to reproduce, affected file/endpoint, and impact.

## Repository Security Practices

- Store `GEMINI_API_KEY` only in untracked `.env` files (use `ai-1-to-1-interview-fixed/backend/.env.example` as a template).
- Restrict `CORS_ORIGINS` before any public deployment.
