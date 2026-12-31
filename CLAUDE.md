# Cardify

Cardify is an Android app that imports Israeli credit-card statements (Excel/CSV), flags unusual
transactions with an Isolation Forest model, and explains why. Users also get monthly statistics, a PDF
report, and can share transactions with friends in chat.

## Commands

Backend, always from `backend/` (model, data and key paths are relative to it), Python 3.12:

- `pip install -r requirements.txt`
- `python generate_data.py && python train_model.py`: creates `data/` and `models/` (both gitignored)
- `python app.py`: serves on port 5001. Needs `backend/serviceAccountKey.json`; without it, startup fails
- `ruff check .` (`pip install ruff==0.17.8`)

Android, from the root (not verified in the cloud container, which cannot reach dl.google.com):

- `sh gradlew :app:assembleDebug`: needs the Android SDK and `app/google-services.json` (gitignored)

There are no automated tests yet.

## Folder map

- `app/src/main/java/com/cardify/app/`: Android app
  - `ui/<screen>/`: Compose screens with their ViewModels; `ui/login/` uses XML activities
  - `data/api/`: Retrofit client and all endpoints (`AuthApiService.kt`)
  - `data/model/`: request and response classes
  - `NetworkConfig.kt`: server address
- `backend/app.py`: Flask entry point, registers the blueprints
- `backend/auth.py`: login, profile, friends, password reset (`/auth`)
- `backend/routes/`: upload and transactions, stats, chat, PDF report (`/api`)
- `backend/services/`: file parsing, validation, ML inference, user profile schema
- `backend/generate_data.py`, `backend/train_model.py`: synthetic data and training

## Data flow

Screen -> ViewModel -> Retrofit with a JWT -> Flask route -> Firestore.
Upload: `file_service` parses -> `data_validator` cleans -> `ml_service` classifies using
`user_profiles/{userId}` -> `users/{userId}/files/{fileId}/transactions`, plus a `monthly_summary` on the
file document that the stats screen reads.

## Project rules

- The default branch is `develop`; `main` is older and has diverged. Branch from `develop`.
- Features are built separately in `train_model.py` and `ml_service.py`. Change both, then retrain.
- Dates are stored as `DD-MM-YYYY` strings, so sorting them as text is not chronological.
- Statement headers and categories arrive in Hebrew. Category names are translated in `routes/upload.py`,
  with a second copy of the dictionary in `routes/report.py`.
- `NetworkConfig.BASE_URL` is a developer's local address; do not commit personal changes to it.
- Never commit `serviceAccountKey.json`, `google-services.json` or `.env`.
