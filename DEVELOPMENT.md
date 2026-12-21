# Developer guide

## Repository layout

- `index.html`, `styles.css`, `script.js` - static landing-page preview.
- `App.js`, `Dashboard.js`, `FeedbackDisplay.js`, `VideoStream.js` - React UI experiments at the repository root.
- `index.js`, `index.css`, `reportWebVitals.js` - remnants of a Create React App entry point.
- `DetectFaces.py`, `Emotions.py`, `backend.py` - AWS Rekognition/S3 Lambda experiments.
- `Summarizer.py` - S3-to-SageMaker transcription summary prototype.
- `OpenAPI.py` - OpenAI Lambda example.
- `package.json`, `package-lock.json` - React dependency and script configuration.
- `manifest.json`, `favicon.ico`, `robots.txt` - static/PWA metadata remnants.
- `transciption-5b60d666-ab4b-4d38-b5bb-f57a12537e14.zip` - dependency artifact with no automated build integration.

## Current entry points

The repository has two independent browser surfaces:

1. The static landing page is the entry point for `python3 -m http.server`.
2. The React files only form a prototype tree. They are not in CRA's expected `src/` tree and the React build entry HTML is missing from `public/`.

Do not assume that editing `App.js` changes the static `index.html` page. Likewise, `script.js` belongs to the static page and is not imported by the React entry point.

## Static development

Serve the repository root:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/`. Stop the server with `Ctrl+C`.

The static page loads GSAP and remote Google Fonts/images. It does not require `npm install`, and browser animation behavior should be checked independently of the AWS scripts.

## React development boundary

The package dependencies can be installed with `npm ci`, but the current directory layout prevents a normal CRA build:

- `index.html` is at the repository root instead of `public/index.html`.
- React source modules are at the repository root instead of `src/`.
- `public/` and `src/` directories do not exist.
- `App.js` is an event-only script rather than an exported React component, while `index.js` imports `App` as a component.
- PWA icon files referenced by `manifest.json` are missing.

Before adopting the React prototype as the deployed app, move and rewrite the entry point, add a conventional public HTML shell and root component, and add an integration test that verifies the actual route renders. Replacing only the README would leave these setup failures undisclosed.

## AWS prototype conventions

Treat each Python file as an isolated Lambda sketch until it has tests and configuration:

- Use environment variables or AWS Systems Manager/Secrets Manager for endpoint names, bucket names, credentials, and API keys.
- Pin and package Python dependencies.
- Use an IAM role scoped to the S3, Rekognition, SageMaker, SNS, and OpenAI API operations the function needs.
- Avoid publishing account IDs, role ARNs, and sample resource names as deployment requirements; replace them with repository configuration.
- Verify each SDK call against the intended AWS service API. Rekognition, Comprehend, and Transcribe do not expose the same operations used by every handler in this repository.
- Confirm that S3 event payload parsing, SNS notification handling, and SageMaker response parsing match the actual deployment contracts.

Example environment variable names for the current sketches:

```text
API_KEY=<OpenAI API key for OpenAPI.py>
```

No `.env` file or environment template exists in the repository. AWS credentials must not be written to a `.env` file under source control.

## Validation

At minimum, validate changes against the surface they affect:

```bash
# Static page
python3 -m http.server 8080

# Locked React dependencies
npm ci

# CRA scripts (currently expected to expose the layout gap)
npm run build
npm test
```

`npm run build` should not be reported as passing in documentation until the CRA directory structure and entry component are repaired. There are no Python or JavaScript test suites in the repository, so no test command currently proves the AWS Lambda handlers or React components work.
