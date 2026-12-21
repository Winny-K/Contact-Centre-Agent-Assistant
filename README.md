# Contact-Centre Agent Assistant

A small RAG project. You describe a customer complaint, it finds similar past complaints and asks an LLM
to suggest what category it is and how those cases were usually handled.

It's one notebook (`main.ipynb`) and it runs locally.

![The Gradio app](screenshot.png)

## What it does

- Takes 300 complaints from a public copy of the CFPB consumer complaints data
  (`BEE-spoke-data/consumer-finance-complaints` on Hugging Face)
- Splits them into chunks (500 characters, 50 overlap), about 1,400 in total
- Embeds the chunks with `all-MiniLM-L6-v2` and stores them in ChromaDB
- For each question, pulls the 5 closest chunks and passes them to `openai/gpt-oss-120b` on Groq
  through a LangChain chain
- Puts a simple Gradio chat box on top

## Running it

You need Python 3.12 and a free Groq API key.

```
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Run the cells in order. It asks for your Groq key when you reach that cell and doesn't save it anywhere.
The last cell starts the Gradio app.

## Things to know

- The CFPB API stopped giving out complaint text this year, which is why I use the Hugging Face copy.
- I started with a Llama model on Groq but it was retired, so it's `gpt-oss-120b` now.
- It's only 300 complaints, so the answers are limited by what gets retrieved.
- I tested it by trying queries by hand. There's no proper evaluation yet.
- Not deployed anywhere yet.

## Still to do

- Turn the notebook into a normal Python app
- Add a Dockerfile
- Some tests
- Deploy it
