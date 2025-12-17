import speech_recognition as sr
import ollama
import asyncio
import edge_tts
import pygame
import os
import time

pygame.mixer.init()

async def speak_async(text):
    filename = "reply.mp3"

    communicate = edge_tts.Communicate(
        text=text,
        voice="en-US-AriaNeural",
        rate="+0%",
        volume="+0%"
    )

    await communicate.save(filename)

    pygame.mixer.music.load(filename)
    pygame.mixer.music.play()

    while pygame.mixer.music.get_busy():
        time.sleep(0.1)

    pygame.mixer.music.unload()
    os.remove(filename)

def speak(text):
    asyncio.run(speak_async(text))



r = sr.Recognizer()
r.pause_threshold = 3.0      # stop after 3 sec silence
r.phrase_threshold = 0.3
r.energy_threshold = 300



with sr.Microphone() as source:
    print("Calibrating microphone...")
    r.adjust_for_ambient_noise(source, duration=1)


messages = [
    {
        "role": "system",
        "content": "You are a helpful, friendly laptop assistant. You can talk about anything."
    }
]

print("Assistant ready. Say 'exit' to quit.")
speak("Hello. I am ready.")


while True:
    with sr.Microphone() as source:
        print("\nListening...")
        audio = r.listen(source)

    try:
        user_input = r.recognize_google(audio)
        print("You:", user_input)

        if user_input.lower() == "exit":
            speak("Goodbye.")
            break

        messages.append({
            "role": "user",
            "content": user_input
        })

      
        response = ollama.chat(
            model="gemma2:2b",
            messages=messages
        )

        assistant_reply = response["message"]["content"]
        print("Assistant:", assistant_reply)

    
        messages.append({
            "role": "assistant",
            "content": assistant_reply
        })

     
        speak(assistant_reply)

    except sr.UnknownValueError:
        print("Didn't catch that.")
    except Exception as e:
        print("Error:", e)
