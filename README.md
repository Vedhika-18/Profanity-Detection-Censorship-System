# 🎧 Profanity Detection & Censorship System

A Python-based application that detects predefined profane words in video audio, transcribes speech using OpenAI Whisper, and censors detected words using beep sounds. The project provides a Streamlit interface for uploading videos and processing their audio.

## 🚀 Features

- Upload video files in MP4, MOV, and MKV formats.
- Extract audio from videos using MoviePy.
- Convert speech into text using OpenAI Whisper.
- Detect predefined profane words using word-level timestamps.
- Censor detected words with beep sounds using PyDub.
- Play original and censored audio through a Streamlit interface.
- Includes a separate Toxic-BERT-based text classification workflow in `censor_logic.py`.

## 🛠️ Technologies Used

- Python
- Streamlit
- OpenAI Whisper
- Hugging Face Transformers
- Toxic-BERT (`unitary/toxic-bert`)
- PyDub
- MoviePy
- FFmpeg

## 📦 Installation & Setup

### 1. Clone the repository

```
git clone https://github.com/Vedhika-18/Profanity-Detection-Censorship-System.git

cd Profanity-Detection-Censorship-System
```

### 2. Create a virtual environment

**Mac/Linux:**

```
python3 -m venv venv
source venv/bin/activate
```

**Windows:**

```
python -m venv venv
venv\Scripts\activate
```

### 3. Install FFmpeg

FFmpeg is required for audio and video processing.

**Mac:**

```
brew install ffmpeg
```

**Ubuntu/Linux:**

```
sudo apt install ffmpeg
```

**Windows:**

Download FFmpeg from [gyan.dev](https://www.gyan.dev/ffmpeg/).

Make sure FFmpeg is available in your system PATH.

### 4. Install Python dependencies

```
pip install -r requirements.txt
```

## ▶️ Running the Application

Start the Streamlit application:

```
streamlit run app.py
```

Open the local URL displayed in your terminal, usually:

```
http://localhost:8501
```

Upload a video and follow the instructions in the application to process its audio.

## 📁 Project Structure

```
Profanity-Detection-Censorship-System/
│
├── app.py
├── censor_logic.py
├── requirements.txt
├── README.md
├── instructions.txt
│
├── videos/       # Sample videos, if needed
├── uploads/      # Uploaded videos
├── processed/    # Generated audio files
└── venv/         # Python virtual environment (not committed)
```

The folders used for uploads and generated files may need to be created locally when running the application.

## 🧠 How It Works

1. The user uploads a video through the Streamlit interface.
2. MoviePy extracts the audio from the video.
3. Whisper transcribes the extracted audio and provides word-level timestamps.
4. The application checks the transcription for predefined profane words.
5. PyDub replaces the corresponding audio segments with beep sounds.
6. The application allows the user to play the original and censored audio.

**Additional functionality:** `censor_logic.py` also contains a separate workflow that uses predefined word lists and the Toxic-BERT model for text classification.

## ⚙️ Requirements

- Python 3.10 or later
- FFmpeg
- Internet connection for downloading Whisper and Hugging Face models when they are first loaded
- Dependencies listed in `requirements.txt`

## 📝 Notes

- Whisper model loading and transcription may take some time depending on your system.
- The Streamlit interface currently checks a predefined list of profane words.
- Toxic-BERT is part of the separate classification workflow and is not directly used by the Streamlit interface.
- The current Streamlit workflow produces censored audio; it does not automatically create a new video with the censored audio.
