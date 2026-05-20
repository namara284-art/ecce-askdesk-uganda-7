# ECCE AskDesk Uganda — Homepage Fallback Render Build

This build fixes the case where `/api/status` works but the homepage `/` returns Internal Server Error.

What changed:
- The full homepage is embedded into `app.py` as a fallback.
- If Render cannot find `frontend/index.html`, it still serves the homepage from inside `app.py`.
- Data is also embedded as a fallback, so `/api/status` should show chunks, FAQs and compliance items above zero.

## Render settings

Build Command:

```bash
python -m pip install --upgrade pip setuptools wheel && pip install -r requirements.txt
```

Start Command:

```bash
python -m uvicorn app:app --host 0.0.0.0 --port $PORT
```

Pre-deploy Command: leave empty.

Root Directory: leave empty.

## Test after deployment

Open:

```text
https://YOUR-RENDER-LINK.onrender.com/api/status
```

Then open:

```text
https://YOUR-RENDER-LINK.onrender.com/
```
