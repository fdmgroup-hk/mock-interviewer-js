# Mock Interviewer

A React + Vite web app for practising interview answers on camera, with AI-generated questions, live delivery feedback, transcription, and detailed feedback reports.

**Live site:** [interview.haydenmlh.com](https://interview.haydenmlh.com/) · **Version:** 1.10.24

![Mock Interviewer in Mock Interview Mode, showing the interviewer view and session controls](docs/mock-interviewer.png)

## Features

- **Two ways to practise** — Practice Mode for working through individual questions, and Mock Interview Mode for a full session with an interviewer view, optional self-view picture-in-picture, and text-to-speech question playback.
- **Questions tailored to the role** — Generate behavioural, technical, or situational questions (3–40 at a time) from a CV, job description, company, and job title, or import your own questions from a URL.
- **Live delivery feedback** — Record audio or video answers while MediaPipe face analysis tracks eye contact and gaze in real time.
- **Automatic transcription** — Transcribe recordings with Deepgram using your own API key, with an in-browser Whisper fallback when no Deepgram key is available.
- **Feedback reports** — Generate AM and detailed per-question reports in parallel, watch them stream in, then preview and download them as PDFs side by side. You can also copy a summary for further work in Gemini.
- **Answer history** — Review previous answers with their transcripts and metrics, saved in browser local storage (latest 20) or in a folder you choose.
- **Bring your own keys** — Use OpenRouter or NVIDIA NIM for question and report generation; keys are stored in your browser and can be cleared or reset in Settings. Includes a theme toggle and a responsive mobile layout.

## How it works

1. Add a CV and job description, then generate a question set — or import your own.
2. Practise individual answers, or run a full mock interview while the app records and analyses your delivery.
3. End the session and generate reports to review what went well and what to improve.

## Quick start

```bash
npm install
npm start
```

`npm run dev` also starts the Vite dev server.

## Configuration

### LLM and transcription keys

1. Open **Settings**.
2. Under **LLM Chat Providers**, enter at least one provider API key (OpenRouter or NVIDIA NIM) and choose a model and base URL.
3. Save the LLM settings, then use **Generate Questions** or **Generate Reports** from the left-side tabs.

Auto provider mode tries OpenRouter first and retries with NVIDIA NIM if OpenRouter fails. Generation can use the current question, transcript, interview metrics, and any CV/JD/company/job-title details you have added. If settings are missing or invalid, the app shows an error explaining what to fix.

Transcription uses your Deepgram key from the browser. NVIDIA NIM calls from a deployed site can be blocked by CORS; if that happens, set `VITE_NIM_BASE_URL` to a proxy endpoint (for example `https://<your-proxy-domain>/v1`) in the repository secrets and re-run the deploy workflow (`main` or `dev`), or override it at runtime with the **NVIDIA NIM Base URL** setting.

<details>
<summary>Importing questions from a URL</summary>

Preload multiple questions when opening the app, either newline-separated:

```text
?questions=Tell%20me%20about%20yourself%0AWhat%20is%20your%20biggest%20strength%3F%0ADescribe%20a%20challenging%20project.
```

or as a repeated parameter:

```text
?q=Tell%20me%20about%20yourself&q=What%20is%20your%20biggest%20strength%3F&q=Describe%20a%20challenging%20project.
```

Imported questions load into the Questions Import list, the first becomes the active question, and duplicates are removed automatically.

</details>

## Platform notes

- Video recording is disabled until camera access is available; disabled actions explain why on hover.
- Folder-based saving and history use the browser File System Access API, so they depend on browser support and permission grants.
- On iPhone browsers, Previous Answers and folder saving are disabled.

## Development

```bash
npm run lint
npm run test
npm run build
```

Run with Docker:

```bash
docker build -t [container_name] -f src/Dockerfile .
docker run -p 5173:5173 [container_name]
```

<details>
<summary>Manual build and deploy (no GitHub Actions)</summary>

1. Build the site and confirm the output exists in `dist/`:

   ```bash
   npm install
   npm run build
   ```

2. Optionally preview the built site with `npm run preview`.
3. Deploy the `dist/` folder to any static host (Netlify, Vercel static, Cloudflare Pages, S3 + CloudFront) as the site root, or publish it manually to a `gh-pages` branch:

   ```bash
   git checkout --orphan gh-pages
   git rm -rf .
   cp -r dist/* .
   git add .
   git commit -m "Manual deploy"
   git push -f origin gh-pages
   ```

   On Windows PowerShell, replace the copy step with `Copy-Item -Recurse -Force dist\* .`
4. For a custom domain, make sure the deployed output includes the `public/CNAME` content, or configure the domain in your host.

</details>

<details>
<summary>GitHub Pages and custom domain</summary>

- Workflows: `.github/workflows/deploy-pages.yml` (production) and `.github/workflows/deploy-pages-dev.yml` (dev)
- Production: `haydenmlh/webcam-interview-analyzer-page`, branch `gh-pages`, domain `interview.haydenmlh.com`
- Dev: `haydenmlh/webcam-interview-analyzer-js` (this repository), branch `gh-pages-dev`, domain `dev.interview.haydenmlh.com`
- Custom domain file: `public/CNAME`
- Required secrets in this repository: `PAGES_DEPLOY_TOKEN` (personal access token with write access to `haydenmlh/webcam-interview-analyzer-page`) and `VITE_NIM_BASE_URL` (NVIDIA NIM proxy base URL used at build time)

After the first deploy, enable GitHub Pages on `haydenmlh/webcam-interview-analyzer-page` with source branch `gh-pages`, then point the DNS CNAME record for `interview.haydenmlh.com` to `haydenmlh.github.io`. For dev, enable GitHub Pages on this repository with source branch `gh-pages-dev` and point `dev.interview.haydenmlh.com` to `haydenmlh.github.io`.

</details>

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.

## License

[GPL-3.0](LICENSE)
