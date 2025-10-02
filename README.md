# keyword-research-AI-agent-
AI-powered keyword research tool built with n8n. Generate 50 SEO-optimized keywords ranked by competition and search volume. Free tier using Groq API.
# Keyword Research AI Agent

AI-powered keyword research tool that generates 50 SEO-optimized keyword suggestions ranked by competition and search volume.

## Features
- 🎯 Generates 70+ keyword variations from 1 seed keyword
- 📊 Analyzes search volume and competition
- 🏆 Ranks keywords by opportunity (low competition + high volume)
- 📁 Exports to CSV

## Tech Stack
- n8n workflow automation
- Groq API (Llama 3.1 70B)
- Free tier - no payment required

## Setup

### Prerequisites
- n8n installed (self-hosted or cloud)
- Groq API key (free at https://console.groq.com)

### Installation

1. Import the workflow:
   - Download `workflow/keyword-research-workflow.json`
   - In n8n: Settings → Import from File
   - Select the JSON file

2. Configure API credentials:
   - Get free API key from https://console.groq.com/keys
   - In n8n workflow, update Header Auth credential:
     - Name: `Authorization`
     - Value: `Bearer YOUR_GROQ_API_KEY`

3. Set your seed keyword:
   - Open "Seed Keyword Input" node
   - Change `seedKeyword` value (e.g., "global internship")

4. Execute workflow:
   - Click "Execute Workflow"
   - Download the generated CSV with 50 ranked keywords

## Usage

Input: `global internship`

Output (CSV):
```csv
rank,keyword,searchVolume,competition,difficulty,opportunityScore
1,how to find global internships,1200,15,easy,8
2,best global internship programs for students,800,18,easy,4
