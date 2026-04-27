# Azure Translator 

A simple language translator built with Python and the Azure AI Translator service.

## What it does
Translates text from English to multiple languages simultaneously using Microsoft's Azure AI Translator API.

## Languages Supported
- English → French (fr)


## Setup

### 1. Clone the repo
```bash
git clone https://github.com/PDurgi/AI-Practice-Code.git
cd AI-Practice-Code
```

### 2. Install dependencies
```bash
pip install azure-ai-translation-text python-dotenv requests
```

### 3. Create a `.env` file
<img width="1903" height="826" alt="image" src="https://github.com/user-attachments/assets/41a9acbe-b1b3-49db-9354-0da060b796dd" />

```
AZURE_TRANSLATOR_KEY=your_key_here
AZURE_TRANSLATOR_ENDPOINT=https://api.cognitive.microsofttranslator.com
AZURE_TRANSLATOR_REGION=your_region_here
```

### 4. Run the notebook
Open `translator.ipynb` in VS Code and run the cells.

## Tech Stack
- Python
- Jupyter Notebook
- Azure AI Translator API
- python-dotenv

## Learning Reference
Built while following the Azure AI certification course on FreeCodeCamp.

## Author
Pooja Durgi
