# Design notes — AI-PORT-02-04

1. **Review before sending:** The user sees the exact text they typed in a modal preview and must explicitly confirm or go back. This makes the send action deliberate and reduces accidental submission.
2. **Native HTML dialog:** I used the browser's `<dialog>` element rather than building a custom modal. It provides native modal semantics and Escape-key behaviour. I also move focus into the dialog and return it to the review button after closing.
3. **Readable, accessible streaming:** The response is simulated in small word-sized updates. A labelled `role="status"` live region politely announces arriving text, while the decorative typing cursor is hidden from assistive technology. The layout is responsive and includes a reduced-motion preference.

**Limitations:** This is a front-end prototype. It does not connect to an AI model or send data anywhere. The request-details panel currently describes the demo payload (message text only); a production system should generate the preview from the exact request payload, including any context, files, or metadata that would be transmitted.
