# Car Damage Copilot

Updated from https://github.com/retkowsky/Azure-AIGEN-demos/tree/main/Car%20damage%20copilot

A car damage analysis web app powered by **Microsoft Foundry** and **GPT-4.1**, built with Gradio.

![Screenshot](screenshot.jpg)

## Features

- Upload a car image and get an instant AI-generated insurance report
- Identifies brand/model, color, licence plate, damage type and location
- Classifies damage location as FRONT, SIDE, or REAR
- Provides confidence level and hashtags
- Interactive Gradio web interface with resizable output

## Prerequisites

- Python 3.9+
- Microsoft Foundry project with a GPT-4.1 deployment
- Azure CLI logged in (`az login`) for `DefaultAzureCredential`

## Setup

1. **Clone / download** this folder

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment variables**

   Create a `.env` file (see `.env.example`):
   ```env
   FOUNDRY_PROJECT_ENDPOINT=https://<your-resource>.services.ai.azure.com
   FOUNDRY_MODEL_DEPLOYMENT_NAME=gpt-4.1
   ```

4. **Authenticate with Azure**
   ```bash
   az login
   ```

## Usage

Open and run the notebook `Car damage Copilot.ipynb` top to bottom.  
The last section launches the Gradio web app at [http://127.0.0.1:7860](http://127.0.0.1:7860).

To stop the app, run the final cell:
```python
car_damage_copilot_webapp.close()
```

## Project Structure

```
├── Car damage Copilot.ipynb   # Main notebook
├── requirements.txt           # Python dependencies
├── .env.example               # Environment variable template
├── .gitignore
├── images/                    # Sample car images
└── screenshot.jpg
```

## Dependencies

| Package | Purpose |
|---|---|
| `openai` | AzureOpenAI client |
| `azure-identity` | DefaultAzureCredential authentication |
| `gradio` | Web app UI |
| `pillow` | Image handling |
| `python-dotenv` | Load `.env` file |
