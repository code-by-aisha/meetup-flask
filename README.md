# marketplace meetup check for Linux Flask

A small Linux Flask project (Python) for this. Lets two people confirm each other before a sale meetup.

Each party verifies a selfie in-app so both know the other matches their profile photo.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Getting started

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Worth knowing

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

## Going further

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

Lift whatever's useful here into your own project.
