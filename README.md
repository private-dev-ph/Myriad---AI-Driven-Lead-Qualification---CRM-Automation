# AI Lead Qualification & CRM Automation

## Overview

This project is an AI-powered lead qualification system built with n8n. It captures inbound leads from a Tally form, validates submissions, scores leads with AI, stores records in NocoDB, detects duplicate leads, routes leads by qualification, and sends email notifications through Resend.

## Problem

Small businesses often receive inbound leads through forms but manually review every submission. This creates slow response times, inconsistent qualification, and poor follow-up prioritization.

## Solution

I built an automation that standardizes the lead intake process:
- Receives form submissions through a public webhook
- Normalizes and validates form data
- Scores the lead using structured AI output
- Stores the lead in a CRM-style NocoDB database
- Detects repeat submissions by email
- Routes Hot, Warm, Cold, and Needs Review leads
- Sends internal email alerts with suggested follow-up replies
- Supports manual batch testing and error handling

## Tech Stack

- n8n
- Tally
- NocoDB
- Docker Desktop
- Cloudflare Tunnel
- Resend
- AI Agent with Structured Output Parser

## Architecture

Tally Form
→ Cloudflare Tunnel
→ n8n Webhook
→ Validation
→ AI Lead Scoring
→ Duplicate Detection
→ NocoDB Create/Update
→ Resend Email Notification

## Key Features

### Lead Intake
Captures form submissions from Tally through a stable Cloudflare Tunnel URL.

### Validation
Invalid submissions are routed to a manual review path before using AI.

### AI Lead Scoring
Scores leads from 0–100 and classifies them as Hot, Warm, Cold, or Needs Review.

### CRM Storage
Stores structured records in NocoDB with lead status, priority, duplicate status, and suggested next steps.

### Duplicate Detection
Checks existing leads by email and updates repeat submissions instead of blindly creating duplicate records.

### Route-Based Notifications
Sends different internal email alerts depending on lead qualification.

### Manual Batch Testing
Includes one-click test data for Hot, Warm, Cold, Invalid, and Repeat Warm scenarios.

## Screenshots

tba

## What I Learned

- Building production-style n8n workflows
- Working with webhooks and external form payloads
- Normalizing Tally multiple-choice fields
- Using structured AI output safely
- Integrating NocoDB as a local CRM
- Sending transactional email with Resend
- Exposing local services with Cloudflare Tunnel
- Designing duplicate detection and test harnesses

## Future Improvements

- Add a front-end dashboard
- Add human approval buttons for suggested replies
- Add lead enrichment
- Add calendar booking automation
- Deploy n8n and NocoDB to a cloud VPS