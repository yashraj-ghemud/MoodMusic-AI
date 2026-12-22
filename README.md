![A face changes from sad to calm to happy and the record colour changes with it](.github/readme-assets/hero.svg)

# MoodMusic

One selfie in, a playlist that fits out.

- Reads the expression on your face with DeepFace, on the machine running the server.
- Or type how you feel instead.
- Asks Gemini for song ideas if you add a key, and uses its own curated lists if you do not.

## Run it

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
python app.py
```

## Good to know

- Every key in `.env` is optional.
- Guessing a mood from a face is a party trick, not a diagnosis.

---

Made by [Yashraj Ghemud](https://github.com/yashraj-ghemud).
