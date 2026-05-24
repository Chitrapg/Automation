# Confluence-Doc-AI
This project automates the creation of Confluence help text documentation by analyzing application screenshots and functional requirement documents (FRD) using **Groq Vision**. It extracts text from PDF-based requirements, processes visual elements from screenshots, and publishes structured HTML documentation directly to your Confluence space.
## Features

- **PDF Text Extraction**: Automatically reads and parses Functional Requirement Documents (FRD).
- **AI-Powered Analysis**: Uses Groq's Vision models (e.g., Llama-3-70b-Scout) to understand UI elements and business logic.
- **Automated Confluence Publishing**: Generates and uploads professional help documentation in XHTML format.
- **Modular Design**: Easy to extend or integrate into existing CI/CD or documentation workflows.
##  Data Preparation

Place your source files in a `data/` directory (git-ignored):
- **PDF**: Place your FRD PDF in `data/` (Eg: `data/Complete_OLMS_FRD.pdf`).
- **Screenshots**: Place your screen images in `data/screenshots/`.

##  Usage

Run the main automation script:
```bash
python .\main.py
```

The script will:
1. Extract text from the reference PDF.
2. Iterate through each screenshot in the `screenshots/` folder.
3. Generate structured help text (Overview, Field Descriptions, Buttons, Validations).
4. Create a new page for each screen in your specified Confluence space.

## Project Structure

- `.\main.py`: Orchestrates the full automation workflow.
- `.\config.py`: Configuration and client initialization.
- `.\groq_vision.py`: Handles AI prompt engineering and vision API calls.
- `.\confluence_client.py`: Manages Confluence REST API interactions.
- `.\pdf_utils.py` & `.\image_utils.py`: Helper functions for file processing.

