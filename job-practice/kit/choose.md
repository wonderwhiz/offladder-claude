# Pick one exercise offline

Save [exercises.json](exercises.json) in a folder and open that folder in a terminal. This optional example uses Python 3 and reads only the local catalogue. It works without internet access. Visiting a linked guide requires a connection.

Start Python with `python3` or `py`. Paste these lines at the Python prompt.

```python
import json, random
from pathlib import Path
cards = json.loads(Path("exercises.json").read_text(encoding="utf-8"))
track = "interview"
pool = [c for c in cards if not track or c["track"] == track]
card = random.choice(pool)
print(card["title"], card["exercise"], card["url"], sep="\n\n")
```

Change `"interview"` to any track below, or use `""` to draw from all 100. To draw again, repeat the last two lines.

| Track | What you practise |
| --- | --- |
| `search` | Finding work |
| `cv` | CVs and resumes |
| `letters` | Cover letters |
| `interview` | Interview practice |
| `followup` | Following up |
| `offers` | Comparing offers |
| `restart` | Starting again |
| `first` | First jobs |
| `change` | Changing careers |
| `ai` | AI at work |

## Try it with a group

Draw a card. Let everyone work alone before comparing answers in pairs. For a full session on interviewing, use the [workshop plan](workshop.md).

[Back to the kit](README.md)
