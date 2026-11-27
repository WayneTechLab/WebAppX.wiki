# Use WebAppXai in other apps

WebAppXai runs in a browser worker. Your app handles sign-in, access to the model files, and the chat interface. The worker generates replies on the device after the files load. Pilot 004 answered 3 of 32 fresh Help desk questions correctly. Label it as a research pilot and retain your app’s curated help.

## Run the reusable Vite example

The private WebAppXai repository includes an example in
`examples/vite-helpdesk` with Firebase email/password sign-in. The Auth
emulator uses the local `demo-webappxai` project on `127.0.0.1:59099`.
You can create a test account and sign in without a live Firebase project.
The browser sends a Firebase ID token to the same-origin model endpoint,
which verifies it against the emulator.

Download and verify the private files as shown below, then follow the example
README to install dependencies and start the app. With the Firebase CLI
installed, run the following from the example directory to test both Vite
development and built preview. The CLI starts and stops the emulator.

```sh
npm ci
npx playwright install chromium
MODEL_DIR="$MODEL_DIR" firebase emulators:exec --only auth --project demo-webappxai 'npm test'
```

Chromium confirmed that signed-out downloads returned 401, an incorrect password
left **Load model** disabled, and sign-in followed by **Load model** verified both
pinned files. The expected reply completed offline with zero network requests.
The build excluded the private files.
[Example and setup commands](https://github.com/WayneTechLab/WebAppXai/tree/f1a590f8b1377e9e704d0ba32ce7f5f069bf4c32/examples/vite-helpdesk)

## Test a multi-turn conversation offline

After loading the model, send a question and a follow-up. The example saves
the last 100 completed exchanges in this browser for the signed-in Firebase
account. Refreshing the same tab restores sign-in and the transcript. Select
**Load model** again to continue. The worker receives up to seven recent
messages, subject to the model's token limit.

**Clear chat** deletes this account's saved transcript and keeps the model
loaded. **Sign out** hides the transcript, cancels any model download, and
terminates the worker. Signing back in as the same user restores saved history.
Another account gets its own history. Storage is scoped to the browser origin,
emulator project and endpoint, and Firebase user ID.

The Chromium test covers offline follow-ups, refresh, account isolation, sign-out
and sign-in, and deletion that survives reload. The offline phases made zero
network requests in Vite development and built preview.

## Back up and restore chat history

While signed in, select **Export chat** to download a versioned JSON file
with up to 100 completed exchanges. The backup is plaintext and contains
only transcript data and format metadata. Keep it where you want your chat
history stored.

Choose **Import chat** and select the JSON backup. The example validates
the file before saving it to the signed-in account. If a transcript already
exists, confirm replacement or cancel to keep it. You can move a backup
between browsers. Export and import work offline after sign-in. **Clear chat**
deletes the saved chat transcript for the current account. The downloaded
backup remains on disk.

Each successful import automatically saves the account's previous transcript
as one restore point. Select **Undo import** to recover it. An import into an
empty chat can also be undone. The restore point survives refresh and signing
back in. Another import replaces it. Undo, Clear chat, or saving a new completed
exchange consumes it. Exported backups include the current transcript only.

Chromium verified offline export, rejection of an invalid file, cancellation
of replacement, and restore after clearing. The restored transcript survived
sign-out and refresh. Chromium also verified offline Undo of a replacement and
of an import into an empty chat after refresh. Vite development and built preview
passed with zero network requests during the offline checks.

## Choose an integration path

- **Apps based on WebAppX.** The template includes runtime v0.1.0, the Help desk, and authenticated downloads. Configure your app’s Firebase sign-in and private asset storage, then follow the [WebAppX Help desk setup](WebAppXai-Help-Desk).
- **An existing Vite app.** Use the runtime library from the private WebAppXai GitHub repository. You’ll need access to that repository for installation and separate access to the private Hugging Face repository to download the model.
- **Other web stacks.** Serve the worker and runtime files emitted by the tagged Vite integration at the same origin under `/webappxai/`. Apply the worker’s Content Security Policy and implement the same message protocol below. Validate this path in your own build and browser.

## Install the runtime and get the model

In your Vite app, install the tagged library and commit the lockfile so consumers resolve the same Git commit.

```sh
npm install git+https://github.com/WayneTechLab/WebAppXai.git#v0.1.0
```

Add `webappxaiRuntimePlugin()` to your existing Vite plugins. The integration serves and builds the runtime at the origin root. On your production host, set the `Content-Security-Policy` header on `/webappxai/worker.js` to the exported `workerCsp` value. It permits WebAssembly and blocks outbound worker connections.

```js
import { defineConfig } from 'vite'
import { webappxaiRuntimePlugin } from '@waynetechlab/webappxai/vite'

export default defineConfig({
  plugins: [webappxaiRuntimePlugin()],
})
```

An authorized operator downloads the pinned files to a private directory outside the public build. Run the verification command from a WebAppXai source checkout that includes the pilot 004 records.

```sh
hf download SatoshiUNO/WebAppXai model.onnx tokenizer.json --revision 3d067dd52560f34b5001779bc7104416025a72ff --local-dir "$MODEL_DIR"
python3 scripts/verify_model.py "$MODEL_DIR" --release pilot-004-docs
```

## Wire up local chat

1. After sign-in, offer a **Load model** button. Serve both files through a same-origin endpoint that checks the user’s access on every download. Keep GitHub and Hugging Face credentials on the operator side.
2. Verify the downloaded byte lengths and SHA-256 digests against the [pilot 004 model pin](https://github.com/WayneTechLab/WebAppX/blob/0b900b6ddda516b1e62e7fd50d00ed0ac6e4365b/src/webappxai/model-pin.json). The library’s original v0.1.0 release manifest describes pilot 003. Load `model.onnx` as an ArrayBuffer and parse `tokenizer.json` as JSON. Fetch the WASM file as an ArrayBuffer from `/webappxai/runtime/ort-wasm-simd-threaded.wasm`.
3. Create the worker with `createPilotWorker()` from `@waynetechlab/webappxai`. Send the load message below with the verified files. Enable chat on `ready`, display `chunk` updates and the final `done` response, and surface errors alongside your curated help.
4. Keep chat history in memory. Terminate the worker and clear the conversation on sign-out. If your app caches model files, key them by user, revision and both digests, verify on reuse, and offer a delete control.

```js
worker.postMessage({ type: 'load', model, tokenizer, wasm }, [model, wasm])
// Send after the worker emits ready.
worker.postMessage({
  type: 'generate',
  messages: [{ role: 'user', content: 'What is WebAppX?' }],
})
```

Test signed-out access, explicit loading after sign-in, and the smoke question after switching the browser offline. Check the network log for zero requests during generation. If your app caches files, also test refresh and a second user account. [Reference Help desk implementation](https://github.com/WayneTechLab/WebAppX/blob/0b900b6ddda516b1e62e7fd50d00ed0ac6e4365b/src/components/shell/WebAppXaiPanel.tsx) · [Private runtime guide](https://github.com/WayneTechLab/WebAppXai)


## Earlier Vite verification before Firebase Auth

On November 27, 2026, a disposable app installed the private GitHub `v0.1.0`
tag and built with Vite 8.1.6. Chromium passed the same checks in development
and in Vite preview of the production build. The fixture used a local password
form and an HTTP-only session cookie. Use your own app's auth provider and
session validation in deployment.

- A signed-out request for the pinned model returned HTTP 401. An incorrect
  password left **Load model** disabled.
- Successful sign-in enabled **Load model**. Neither pilot file was requested
  before the user selected it.
- The app fetched both pinned files from its own origin and verified their
  SHA-256 digests and lengths. The production build contained neither file.
- After loading, Chromium went offline and answered “What is WebAppX?” with
  zero network requests. Both modes served the worker with `connect-src 'none'`.

Vite preview verifies the built assets locally. Your deployment needs its own
authenticated model endpoint and the worker header configured on the host.
