# BriefReady

**Turn vague client requests into clearer, reviewable project briefs.**

BriefReady is a lightweight, browser-based project discovery tool. It takes a client's unstructured request and creates an editable draft that helps a project team identify explicit statements, vague wording, missing decisions, suggested deliverables, and questions to clarify with the client.

## Features

- Paste a client's original project request and preserve it verbatim.
- Separate statements that appear explicit from wording that may need clarification.
- Flag common discovery gaps such as platform, audience, budget, timeline, deliverables, content ownership, approvals, hosting/support, and success measures.
- Edit the generated project title, overview, requirements, unclear wording, and missing decisions.
- Add, edit, remove, and track deliverables in a checklist.
- Edit and add client clarification questions.
- Track whether the draft has been reviewed with the client.
- Copy the complete brief or download it as a `.txt` file.
- Responsive layout for desktop and mobile browsers.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- DOM APIs
- Clipboard API
- Blob and object URL APIs for text export

The current MVP uses local, deterministic phrase/regular-expression heuristics. It does **not** call an external AI model or require a backend, API key, account, or database.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

For a local development server, open the folder in Visual Studio Code and use the Live Server extension on `index.html`.

## Deploy with GitHub Pages

1. Push this repository to GitHub.
2. Open the repository's **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then save.
5. Wait for the Pages deployment to finish. GitHub will show the public website URL in the Pages section.

For a repository named `briefready` under the account `YOUR-USERNAME`, the expected Pages URL format is:
`https://YOUR-USERNAME.github.io/briefready/`

Replace `YOUR-USERNAME` with your GitHub username. The URL becomes active only after you publish and GitHub Pages completes deployment.

## Suggested repository description

A browser-based project brief generator that turns vague client requests into editable requirements, clarification questions, and deliverables checklists.

## Known limitations

- Analysis is heuristic and may misclassify a sentence. It is a drafting aid, not an AI understanding system or a substitute for human review.
- “Confirmed requirements” means statements that appear explicit in the source text; it does not mean the client has approved them.
- Generated deliverables and questions are suggestions and should be validated with the client.
- The MVP does not persist projects to a server or provide multi-user collaboration.
- The current app exports a text file. Native PDF/DOCX export is a future enhancement.

## Roadmap ideas

1. Add optional AI-assisted extraction with evidence and confidence labels.
2. Add local autosave, project history, and secure shareable review links.
3. Add client comments, approvals, and polished PDF/DOCX export.

## Project status

Round 2 MVP — core workflow implemented. Public deployment and repository publication are to be completed by the project owner.

## License

This project is provided under the MIT License. See `LICENSE`.
