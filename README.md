# PDF OCR with Mistral AI & n8n

A powerful n8n workflow that extracts and processes content from PDF documents using Mistral AI's OCR capabilities and Google Gemini for intelligent content extraction.

## Features

- PDF Upload Interface: Simple form-based PDF submission
- Advanced OCR: Leverages Mistral AI's latest OCR model for accurate text extraction
- AI-Powered Content Extraction: Uses Google Gemini to parse and explain document contents intelligently
- Automated Pipeline: Seamless workflow from upload to structured output
- Markdown Output: Converts PDF pages to clean markdown format

## How It Works

1. **Upload**: Submit a PDF through the web form
2. **Process**: File is uploaded to Mistral AI's OCR service
3. **Extract**: OCR processes the document and returns structured data with markdown
4. **Analyze**: Google Gemini LLM extracts meaningful information and provides content explanations
5. **Output**: Receive structured, analyzed content from your PDF

## Requirements

- n8n (self-hosted or cloud)
- Mistral AI API access
- Google Gemini API access

## Installation

### Step 1: Import Workflow

1. Open your n8n instance
2. Go to **Workflows** → **Import from File**
3. Select `OCR with Mistral.json`
4. Click **Import**

### Step 2: Configure API Credentials

**Mistral AI API Key:**
1. Sign up at [Mistral AI](https://mistral.ai/)
2. Generate an API key from your dashboard
3. In the workflow, update all nodes with `Authorization` headers
4. Replace `YOUR_MISTRAL_API_KEY` with your actual API key

**Google Gemini Credentials:**
1. Go to [Google AI Studio](https://aistudio.google.com/)
2. Create or use existing API credentials
3. In n8n, go to **Credentials** → **Add Credential** → **Google PaLM API**
4. Enter your credentials
5. Link the credential to the **Google Gemini Chat Model** node

### Step 3: Activate Workflow

1. Open the imported workflow
2. Click the **Active** toggle in the top-right corner
3. Copy the webhook URL from the **PDF Form Submission** node

## Usage

1. Navigate to the webhook URL (form submission endpoint)
2. Upload a PDF file through the web form
3. Wait for processing (typically 10-30 seconds depending on PDF size)
4. Receive extracted and analyzed content

## Workflow Architecture

```
PDF Upload (Form)
    ↓
Dump to Mistral OCR (Upload File)
    ↓
GET FROM OCR (Retrieve File URL)
    ↓
POST THE Result to OCR (Process with Mistral OCR)
    ↓
Information Extractor (Extract with Google Gemini)
    ↓
Structured Output
```

## Tech Stack

- **n8n**: Workflow automation platform
- **Mistral AI OCR**: Document processing and text extraction
- **Google Gemini**: AI-powered content analysis
- **LangChain**: Information extraction framework

## Security Note

**Important**: Never commit your API keys to version control. The workflow file contains placeholders that you must replace with your actual credentials.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the MIT License.

## Issues

If you happen to have any problems, please open an issue on GitHub.

---

Made with n8n, Mistral AI, and Google Gemini
