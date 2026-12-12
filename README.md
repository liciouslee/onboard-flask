# remote onboarding check for Linux Flask

Verifies a new user during a fully remote sign-up. Written in Python, targeting Linux Flask.

The user uploads an ID, takes a selfie, and we match the two before the account is created.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Setup

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

## See also

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

Lift whatever's useful here into your own project.
