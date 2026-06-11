Here are a few **complete, working Python scripts** that are simple enough for a beginner orientation session but powerful enough to impress an audience.

# 1. Bulk Rename All Pictures in a Folder

```python
import os

folder = "photos"

files = os.listdir(folder)

for index, filename in enumerate(files, start=1):
    extension = os.path.splitext(filename)[1]

    old_path = os.path.join(folder, filename)
    new_path = os.path.join(folder, f"Photo_{index}{extension}")

    os.rename(old_path, new_path)

print("Renaming completed!")
```

**Before**

```
IMG_1234.jpg
DSC001.jpg
Vacation.jpg
```

**After**

```
Photo_1.jpg
Photo_2.jpg
Photo_3.jpg
```

---

# 2. Organize Downloads Folder Automatically

```python
import os
import shutil

source_folder = "Downloads"

file_types = {
    "Images": [".jpg", ".png", ".jpeg"],
    "PDFs": [".pdf"],
    "Videos": [".mp4", ".avi"],
    "ZIP": [".zip"]
}

for file in os.listdir(source_folder):
    file_path = os.path.join(source_folder, file)

    if os.path.isfile(file_path):

        extension = os.path.splitext(file)[1].lower()

        for folder_name, extensions in file_types.items():

            if extension in extensions:

                destination = os.path.join(source_folder, folder_name)

                os.makedirs(destination, exist_ok=True)

                shutil.move(file_path,
                            os.path.join(destination, file))

                print(f"Moved {file}")
```

---

# 3. Generate QR Codes from Names

Install:

```bash
pip install qrcode
```

Code:

```python
import qrcode

names = ["Ali", "Ahmed", "Sara", "Ayesha"]

for name in names:

    img = qrcode.make(name)

    img.save(f"{name}.png")

print("QR codes generated.")
```

---

# 4. Convert Text to Speech

Install:

```bash
pip install pyttsx3
```

Code:

```python
import pyttsx3

engine = pyttsx3.init()

engine.say("Welcome to Python Orientation Session")

engine.runAndWait()
```

Audience reaction:

> Computer starts talking.

---

# 5. Speech to Text

Install:

```bash
pip install SpeechRecognition pyaudio
```

```python
import speech_recognition as sr

r = sr.Recognizer()

with sr.Microphone() as source:

    print("Speak now...")

    audio = r.listen(source)

try:
    text = r.recognize_google(audio)

    print("You said:", text)

except:
    print("Could not understand")
```

---

# 6. Face Detection with Webcam

Install:

```bash
pip install opencv-python
```

```python
import cv2

face_cascade = cv2.CascadeClassifier(
    cv2.data.haarcascades +
    'haarcascade_frontalface_default.xml'
)

cap = cv2.VideoCapture(0)

while True:

    ret, frame = cap.read()

    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

    faces = face_cascade.detectMultiScale(
        gray,
        1.3,
        5
    )

    for (x, y, w, h) in faces:

        cv2.rectangle(
            frame,
            (x, y),
            (x+w, y+h),
            (255, 0, 0),
            2
        )

    cv2.imshow("Face Detection", frame)

    if cv2.waitKey(1) == 27:
        break

cap.release()
cv2.destroyAllWindows()
```

Press **ESC** to exit.

---

# 7. Create 100 Passwords Instantly

```python
import random
import string

for i in range(10):

    password = ''.join(
        random.choices(
            string.ascii_letters +
            string.digits,
            k=12
        )
    )

    print(password)
```

---

# 8. Bulk Convert Images to PDF

Install:

```bash
pip install pillow
```

```python
from PIL import Image
import os

images = []

for file in os.listdir("photos"):

    if file.endswith(".jpg"):

        img = Image.open(
            os.path.join("photos", file)
        ).convert("RGB")

        images.append(img)

images[0].save(
    "output.pdf",
    save_all=True,
    append_images=images[1:]
)

print("PDF created.")
```

---

# 9. Download YouTube Video

Install:

```bash
pip install yt-dlp
```

```python
from yt_dlp import YoutubeDL

url = input("Enter URL: ")

ydl_opts = {}

with YoutubeDL(ydl_opts) as ydl:
    ydl.download([url])
```

---

# 10. AI Chatbot in a Few Lines

Install:

```bash
pip install openai
```

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_API_KEY"
)

question = input("Ask anything: ")

response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role":"user",
         "content":question}
    ]
)

print(response.choices[0].message.content)
```

