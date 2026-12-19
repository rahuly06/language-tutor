# Language tutor

Practice a language through a Gradio chat interface. Choose the language you want to learn, your native language, and a proficiency band from A1/A2 through C1/C2. Switch between learning, practice, testing and dictionary modes.

## Start a session

1. In a Python virtual environment, run `python -m pip install -r requirements.txt`.
2. Copy [.env.example](.env.example) to `.env` in the project root and fill in `GROQ_API_KEY` locally.
3. Run `python app.py` and open the local address printed by Gradio.
4. Try German with English explanations at A1/A2. Select **practice** and enter “Help me order a coffee in Berlin.” Switch to **Dictionary** to look up a word from the exchange.

## How a message is handled

[app.py](app.py) collects the settings and conversation history. [main.py](main.py) builds the tutor instructions and uses the OpenAI Python client to send requests to Groq. Chat messages leave your computer, so avoid including private information.

The [exploration notebook](notebooks/language_tutor.ipynb) is separate from the Gradio entry point.
