# SpeechInsight: Speech Analysis and Interview Feedback System

## Overview

SpeechInsight is a speech analysis system that converts audio input into text and evaluates communication patterns. It provides insights into speaking pace, sentence structure, and filler word usage to help improve interview and presentation skills.

## Features

* Speech-to-text conversion using OpenAI Whisper
* Word count and sentence analysis
* Speaking rate calculation (Words Per Minute)
* Filler word detection
* Rule-based feedback on confidence and clarity

## Tech Stack

* Python
* OpenAI Whisper
* Librosa

## Workflow

1. Audio input is provided to the system
2. Whisper model converts speech to text
3. Text is analyzed for structure and word usage
4. Audio is analyzed for duration and speaking rate
5. Feedback is generated based on extracted features

## Example Output

* Word Count: 104
* Speaking Speed: 151 WPM
* Filler Words: 3
* Feedback:

  * Speech pace is normal (good confidence)
  * Filler word usage is good

## How to Run

1. Install dependencies:
   pip install -r requirements.txt

2. Run the notebook:
   Open `main.ipynb` and execute all cells

## Future Improvements

* Emotion detection using audio features
* Real-time speech analysis
* Advanced NLP-based feedback

## Author

Archit
