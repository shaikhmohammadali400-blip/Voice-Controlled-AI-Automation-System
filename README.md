# Voice-Controlled-AI-Automation-System
<img width="1453" height="966" alt="image" src="https://github.com/user-attachments/assets/96fa8a6a-0122-40e2-822d-7aeef6cdbfc2" />

import pyttsx3
import speech_recognition as sr
import os
import time
import webbrowser
from reportlab.pdfgen import canvas
from openai import OpenAI

# ------------------ OPENAI CLIENT ------------------ #
client = OpenAI(api_key="YOUR_OPENAI_API_KEY")

# ------------------ TEXT TO SPEECH ------------------ #
engine = pyttsx3.init("sapi5")
engine.setProperty("rate", 170)

def speak(text):
    print("Jarvis:", text)
    engine.say(text)
    engine.runAndWait()

# ------------------ SPEECH TO TEXT ------------------ #
def take_command():
    recognizer = sr.Recognizer()
    with sr.Microphone() as source:
        print("Listening...")
        recognizer.adjust_for_ambient_noise(source)
        audio = recognizer.listen(source)

    try:
        print("Recognizing...")
        command = recognizer.recognize_google(audio)
        print("You said:", command)
        return command.lower()

    except Exception:
        speak("Sorry, I did not catch that.")
        return ""

# ------------------ AI VOICE AGENT ------------------ #
def ask_ai(question):
    try:
        response = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[
                {"role": "system", "content": "You are Jarvis, a smart and helpful voice assistant."},
                {"role": "user", "content": question}
            ]
        )
        reply = response.choices[0].message.content
        return reply

    except Exception as e:
        return "Sorry, I am unable to connect to my AI brain."

# ------------------ MAIN PROGRAM ------------------ #

speak("Jarvis activated. How can I help you?")

while True:
    command = take_command()

    if "open youtube" in command:
        speak("Opening YouTube")
        webbrowser.open("https://www.youtube.com")

    elif "open google" in command:
        speak("Opening Google")
        webbrowser.open("https://www.google.com")

    elif "open whatsapp" in command:
        speak("Opening WhatsApp")
        webbrowser.open("https://web.whatsapp.com")

    elif "open notepad" in command:
        speak("Opening Notepad")
        os.system("notepad")

    elif "open calculator" in command:
        speak("Opening Calculator")
        os.system("calc")

    elif "open command prompt" in command:
        speak("Opening Command Prompt")
        os.system("start cmd")

    elif "open settings" in command:
        speak("Opening Windows Settings")
        os.system("start ms-settings:")

    elif "open file manager" in command:
        speak("Opening File Explorer")
        os.system("explorer")
    
    elif "open chatgpt" in command:
        speak("Opening ChatGPT")
        webbrowser.open("https://chatgpt.com/")

    elif "make pdf" in command:
        speak("Creating PDF")
        c = canvas.Canvas("jarvis_created.pdf")
        c.drawString(100, 750, "PDF created by Jarvis")
        c.save()
        speak("PDF created successfully")

    elif "stop jarvis" in command or "exit" in command:
        speak("Goodbye sir")
        break

    elif command != "":
        speak("Let me think...")
        ai_reply = ask_ai(command)
        speak(ai_reply)
