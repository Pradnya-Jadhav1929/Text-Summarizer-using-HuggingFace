## Text Summarizer using Hugging Face Transformers

Project Overview
This project is an AI-powered text summarization application built using Python, FastAPI, and Hugging Face Transformers. It uses a fine-tuned T5 model to generate concise summaries from longer text inputs.

Features
- Generate concise summaries from lengthy text.
- Uses a fine-tuned T5 Transformer model.
- Integrates Hugging Face for model hosting and loading.
- Simple web interface built with HTML.
- Backend powered by FastAPI.

Technologies Used
- Python
- Hugging Face Transformers
- T5 (Text-to-Text Transfer Transformer)
- FastAPI
- HTML
- PyTorch
  
Model

The trained model is hosted on Hugging Face and loaded directly by the application.
Hugging Face Model: https://huggingface.co/pradnya-jadhav/text-summarizer-t5

 How It Works
1. The user enters text into the web interface.
2. The FastAPI backend receives the input.
3. The T5 Transformer model processes the text.
4. The application generates and displays the summarized output.

 Future Improvements
- Improve summarization quality.
- Add support for larger text inputs.
- Enhance the user interface and user experience.
