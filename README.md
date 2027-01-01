# BioLab Assistant — Message Review Prototype

A small, responsive, single-page prototype for task **AI-PORT-02-04**.

## Run locally
1. Download and extract the ZIP.
2. Open `index.html` in a modern browser, or open the folder in VS Code and use Live Server.
3. Type a sample question and choose **Review before sending**.
4. Review the message, choose **Go back** or **Confirm & send**, then observe the simulated response.

No build step, package installation, API key, external service, or real AI model is required.

## Features
- A review dialog appears before a message is added to the conversation.
- The preview uses `textContent` so user input is displayed as text, not interpreted as HTML.
- Native `<dialog>` provides modal behaviour and Escape-to-close support.
- Keyboard focus moves into the dialog and returns to the review button when it closes.
- Responsive layout adapts to narrow screens.
- The simulated response is announced through a labelled polite live region.
- Reduced-motion preferences are respected.
- The UI clearly states that this is a demo and no real provider or cloud data is connected.

## Scope and limitations
This is a front-end demonstration only. It does not send data to BioLab.run, an AI provider, a server, or a cloud account. The request-details panel is illustrative and currently represents only the typed message. A production implementation would need to derive the preview from the exact payload, disclose any attached files or contextual data, and ensure the displayed details match what is actually transmitted.

## Files
- `index.html` — complete runnable prototype.
- `DESIGN_NOTES.md` — three design decisions and limitations.
- `RECORDING_SCRIPT.md` — suggested one-minute walkthrough.
- `AI_DISCLOSURE.txt` — transparent AI assistance disclosure template.
1. GitHub repository
https://github.com/Prince841417/BioLab-Assistant-Prototype

2. Live website
https://prince841417.github.io/BioLab-Assistant-Prototype/

3. Design notes
https://github.com/Prince841417/BioLab-Assistant-Prototype/blob/main/DESIGN_NOTES.md
