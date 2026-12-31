# 📝 GenAI LinkedIn Post Generator for Techies

Generates LinkedIn posts for developers and AI engineers. Pick a topic, a length and a language, and the app writes a post in a style learned from example posts.

**Live demo:** https://genai-linkedin-post-generator-for-techies.streamlit.app/

## Features
- Topics such as developer life, full stack, AI, ML and MLOps
- Post length: short, medium or long
- Languages: English and Hinglish
- Few-shot prompting: example posts in `data/` steer the tone and style, so no input from the user is needed

## Tech stack
Python, Streamlit, LangChain, Groq (Meta Llama 3.2), few-shot prompting

## How it works
1. `preprocess.py` reads the example posts and extracts tags and metadata.
2. `few_shot.py` selects example posts that match the chosen topic, length and language.
3. `post_generator.py` builds the prompt from those examples and calls the model through `llm_helper.py`.
4. `main.py` is the Streamlit interface.

## Run locally
```
git clone https://github.com/ishan-kapoor/GenAi-LinkedIn-Post-Generator-for-Techies.git
cd GenAi-LinkedIn-Post-Generator-for-Techies
pip install -r requirements.txt
cp .env.example .env      # then put your own key inside
streamlit run main.py
```

`.env` needs:
```
GROQ_API_KEY=your_key_here
```
Get a key from the Groq console.

> Optional line (keep only if it is true): Built while learning LangChain few-shot prompting from public tutorials, then adapted for tech topics and Hinglish output.

## Author
Ishan Kapoor: [GitHub](https://github.com/ishan-kapoor) | [LinkedIn](https://linkedin.com/in/ishankpr)
