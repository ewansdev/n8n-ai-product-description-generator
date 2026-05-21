# n8n AI Product Description Generator

This project is a beginner-friendly AI automation workflow built with n8n and OpenAI.

The workflow demonstrates how dynamic product information can be passed into an AI model to automatically generate clean and professional product descriptions.

## Workflow Structure

```text
Manual Trigger
→ Edit Fields
→ OpenAI (Message a Model)
→ Edit Fields
```

## Features

* Dynamic prompt generation
* OpenAI integration
* Structured AI output
* Beginner-friendly n8n workflow
* Clean data transformation

## Example Input

```json
{
  "produkt": "Bluetooth Lautsprecher",
  "zielgruppe": "Technofans",
  "besonderheit": "starker Bass und Akkulaufzeit"
}
```

## Example Output

```json
{
  "produkt": "Bluetooth Lautsprecher",
  "ki_text": "Dieser leistungsstarke Bluetooth-Lautsprecher überzeugt mit sattem Bass und langer Akkulaufzeit – perfekt für Technofans."
}
```

## Requirements

* Docker
* n8n
* OpenAI API Key

## Setup

1. Install Docker
2. Start n8n locally
3. Import the workflow JSON file
4. Add your OpenAI credentials
5. Execute the workflow

## Learning Goals

This workflow was created to learn:

* n8n basics
* node connections
* dynamic expressions
* OpenAI integration
* structured output handling

## Future Improvements

Possible future extensions:

* Shopify integration
* Google Sheets integration
* Telegram notifications
* SEO text generation
* automated e-commerce workflows

## Security Note

This repository does not contain any API keys or sensitive credentials.

Before uploading your own workflows:

* never upload `.env` files
* never upload API keys
* never publish passwords or tokens
