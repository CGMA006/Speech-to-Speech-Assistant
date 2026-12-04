# Speech-to-Speech Assistant

A voice assistant that runs on your laptop. You speak, it answers out loud.

1. Your microphone is recorded and turned into text with Google speech recognition.
2. The text goes to a local LLM (Gemma 2, 2B) running in [Ollama](https://ollama.com).
3. The reply is spoken back with Microsoft Edge text-to-speech.

The assistant remembers the whole conversation until you say **"exit"**.

## Requirements

- Python 3.10+
- A microphone
- [Ollama](https://ollama.com) installed, with the model pulled:

  ```bash
  ollama pull gemma2:2b
  ```

## Setup

```bash
pip install -r requirements.txt
python s2s.py
```

On Windows, if `pyaudio` fails to install, try `pip install pipwin` then `pipwin install pyaudio`.

## Configuration

Edit `s2s.py` to change:

- **Model:** `model="gemma2:2b"` (any model you have in Ollama)
- **Voice:** `voice="en-US-AriaNeural"` (run `edge-tts --list-voices` to see others)
- **Silence before it stops listening:** `r.pause_threshold = 3.0`

## Built with

Python, SpeechRecognition, Ollama, edge-tts, pygame
