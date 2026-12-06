# Repository for final project

## Project structure

```
final_project/
├── EmotionDetection/
│   ├── __init__.py
│   └── emotion_detection.py
├── static/mywebscript.js      (provided by the lab repo)
├── templates/index.html       (provided by the lab repo)
├── server.py
├── test_emotion_detection.py
└── README.md
```

## Run

```bash
python3.11 -m pip install flask requests pylint
python3.11 server.py
```

Then open port 5000 and enter a statement.

## Test and lint

```bash
python3.11 test_emotion_detection.py
pylint server.py
```
