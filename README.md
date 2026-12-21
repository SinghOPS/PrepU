# PrepU

PrepU is a hackathon prototype for practicing interview delivery and receiving structured feedback. The repository combines a browser landing page with React component experiments and AWS-oriented Python Lambda prototypes for video, emotion, transcription, and summary analysis.

The live landing page is intended to be a static site at [singhops.github.io/PrepU](https://singhops.github.io/PrepU/). This repository is an incomplete prototype: the browser components and AWS functions are not yet wired into one deployed end-to-end application.

## What is implemented

- A static landing page in `index.html` with the PrepU navigation, hero images, and footer styling.
- Responsive styling and GSAP-based entrance animations in `styles.css` and `script.js`.
- React 18 component experiments in `App.js`, `Dashboard.js`, `VideoStream.js`, and `FeedbackDisplay.js`.
- AWS Lambda prototypes for Rekognition face detection/emotion analysis, transcription-oriented processing, SageMaker summarization, and an OpenAI response example.
- A Create React App package configuration (`package.json`) for the React experiments.

## Prototype status

| Area | Repository evidence | Current status |
| --- | --- | --- |
| Static landing page | `index.html`, `styles.css`, `script.js` | Usable as a static preview |
| React entry point | `index.js`, `App.js` | Incomplete layout: the files are not in the conventional `src/` and `public/` CRA directories |
| Camera preview | `VideoStream.js` | Requests browser camera access through `navigator.mediaDevices.getUserMedia` |
| Feedback/dashboard UI | `FeedbackDisplay.js`, `Dashboard.js` | Render placeholders only; no complete data flow |
| AWS video analysis | `DetectFaces.py`, `Emotions.py`, `backend.py` | Standalone Lambda sketches with fixed bucket, object, role, and topic values |
| Transcript summary | `Summarizer.py` | Reads a fixed S3 JSON object and invokes a fixed SageMaker endpoint |
| OpenAI example | `OpenAPI.py` | AWS Lambda handler that reads `API_KEY` and calls GPT-3.5 |

## Architecture

```text
Browser landing page
  index.html + styles.css + script.js

React prototype (not currently connected to the landing page)
  index.js -> App.js
              -> VideoStream.js
              -> FeedbackDisplay.js
              -> Dashboard.js

AWS proof-of-concept functions
  S3 interview video
      -> Rekognition face/video detection (DetectFaces.py / backend.py)
      -> emotion frame analysis (Emotions.py)
      -> transcription data
      -> SageMaker summarization (Summarizer.py)
  OpenAI example (OpenAPI.py)
```

There is no shared API contract or deployment script connecting these pieces. AWS resource names and credentials are not automatically provisioned.

## Run a static preview

The landing page can be previewed directly with any static file server. From the repository root:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080/`. The page uses remote fonts and image URLs, so network access is required for those assets.

## React and package scripts

Install the locked dependencies:

```bash
npm ci
```

The package declares standard Create React App scripts:

```bash
npm start
npm test
npm run build
npm run eject
```

As checked in this repository, `npm start` and `npm run build` are not a complete working setup because CRA expects source files under `src/` and the HTML entry point under `public/`. The React files currently live at the repository root, and `public/` does not exist. Do not treat the scripts as evidence that the prototype is deployed as a React application.

Use the static preview above for the current landing page.

## AWS Lambda prototypes

These scripts require AWS credentials and permissions outside the browser. They are sketches, not an installed application.

Common requirements:

- Python and the AWS SDK (`boto3`)
- AWS credentials with access to the resources referenced by the selected script
- Service-specific resources and IAM permissions
- Additional Lambda dependencies, such as OpenCV for `Emotions.py` and the OpenAI Python package for `OpenAPI.py`

Before invoking a script, replace or parameterize its hard-coded values:

- `DetectFaces.py`: S3 bucket `face-detection-vid`, video `Sequence 01.mp4`, SNS topic ARN, Rekognition role ARN
- `Emotions.py`: S3 bucket `face-detection-vid` and video `AdvaitEmotions.mp4`
- `Summarizer.py`: S3 bucket `prepudata`, JSON key `samplejob.json`, SageMaker endpoint name
- `backend.py`: S3 bucket `my-bucket`, Rekognition region/resources, and AWS service behavior
- `OpenAPI.py`: Lambda environment variable `API_KEY`

AWS credentials should come from an IAM role or local credential provider, never be committed to source. The checked-in transcription ZIP appears to be a dependency bundle for a transcription experiment and is not referenced by an install or build script.

## Known limitations

- No backend or frontend API integration is present.
- Several AWS handlers use fixed sample resources and are not reusable without configuration.
- `Emotions.py` reads OpenCV frames, but its final emotion aggregation may run without any detected emotions.
- `backend.py` combines APIs that do not match the AWS SDK method names used elsewhere (`Comprehend.transcribe_video` and Rekognition `detect_faces` are not valid general-purpose handlers for this event shape).
- There are no test files in the repository.
- The React component files contain placeholders and do not expose a completed interview session flow.
- The manifest and some React assets reference `logo192.png` and `logo512.png`, which are not present in the repository.

## Developer documentation

See [DEVELOPMENT.md](DEVELOPMENT.md) for repository layout, change boundaries, validation commands, and AWS prototype conventions.
