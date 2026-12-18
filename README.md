# Love Heart 3D

3D rotating neon pink heart formed by "I love you" in 28 languages with sparkles, rendered with Python (`numpy` + `pygame`).

## Run Locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Interactive window
python src/love_heart.py

# Export MP4 video (1080x1920, 30 FPS)
python src/love_heart.py --export social --scale 1.0
```
