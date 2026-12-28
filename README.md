# Chatbot Okum

A Python **Flask** chatbot API for customer support and personalized perfume recommendations, combining FAQ matching with a structured olfactory guide and product catalog.

## Features

- **FAQ Customer Support**: Matches user questions against a structured FAQ knowledge base (`faq_servizio_clienti.txt`).
- **Perfume Recommendations**: Searches the product catalog (`docs.json`, `prodotti.json`) and olfactory notes (`guida_olfattiva.txt`) to suggest matching fragrances.
- **REST API**: Exposes a `POST /chat` endpoint accepting JSON payloads (`{"message": "..."}`) and returning JSON replies.
- **Deployment Ready**: Includes `render.yaml` for deployment on Render.

## Tech Stack

- **Python** & **Flask**
- **NLP / Retrieval**: `transformers`, `torch`, `sentence-transformers`, `faiss-cpu`

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/nicolamonaco1/chatbot_okum-.git
   cd chatbot_okum-
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Configure any required environment variables in a local `.env` file (excluded from Git via `.gitignore`).
4. Run the application:
   ```bash
   python app.py
   ```

## Example Request

```bash
curl -X POST http://localhost:5000/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Consigliami un profumo con note fresche"}'
```
