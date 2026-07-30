# 🎤 Listener Module

The **Listener** module is responsible for capturing voice input from the microphone and converting spoken speech into text using the **Faster-Whisper** speech recognition model. It serves as the speech input component of the AI Companion project.

## ✨ Features

* 🎙️ Records audio from the microphone.
* ⚡ Fast speech-to-text conversion using Faster-Whisper.
* 🌍 Supports configurable recognition language.
* 💻 Optimized for CPU execution with INT8 quantization.
* 🗑️ Automatically removes temporary audio files after transcription.
* 🔧 Adjustable recording duration and sample rate.

---

## 🛠️ Technologies Used

* Python 3
* Faster-Whisper
* SoundDevice
* SciPy

---

## 📂 Project Structure

```
Listening.py
```

---

## ⚙️ Default Configuration

| Parameter          | Default Value |
| ------------------ | ------------- |
| Model              | base          |
| Device             | CPU           |
| Compute Type       | int8          |
| Language           | English (en)  |
| Sample Rate        | 16000 Hz      |
| Recording Duration | 3 seconds     |

---

## 🚀 How It Works

1. Loads the Faster-Whisper speech recognition model.
2. Records audio from the selected microphone.
3. Saves the recording as a temporary WAV file.
4. Transcribes speech into text.
5. Deletes the temporary audio file.
6. Returns the recognized text.

---

## 💻 Example Usage

```python
from Listening import Listener

listener = Listener()

text = listener.listen()

print(text)
```

---

## 📌 Methods

### `record()`

Records audio from the microphone and stores it as a temporary WAV file.

### `transcribe()`

Converts the recorded audio into text using the Faster-Whisper model.

### `listen()`

Executes the complete pipeline:

* Record audio
* Transcribe speech
* Delete temporary file
* Return recognized text

---

## 📈 Future Improvements

* Voice Activity Detection (VAD)
* Wake-word detection
* Continuous listening mode
* Multi-language speech recognition
* Automatic microphone selection
* Noise suppression
* Streaming transcription
* Confidence score output

---

## 👨‍💻 Author

**Vansh Kumar**

B.Tech CSE (AI & ML)

Speech Recognition Module for the AI Companion Project.
