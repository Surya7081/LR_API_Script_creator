# Request Forge — VuGen Script Builder

Open `index.html` in a current browser, or host the folder as a static website. There is no build step, backend, or third-party dependency.

Choose the output style in the preview panel:

- **Web HTTP/HTML** accepts HTTP/HTTPS endpoints, methods, headers, and optional request bodies. Bodyless GET requests generate `web_url`; other requests generate `web_custom_request`.
- **Web Services** keeps the same generic endpoint/method/header/body inputs and generates VuGen `web_rest` calls. Request bodies use `EncType=raw`; headers are emitted in the `HEADERS` / `ENDHEADER` structure.

The preview updates as you edit; use the tabs to preview `vuser_init.c`, `Action.c`, `vuser_end.c`, and `README.txt`. Download exports all four files in a protocol-specific ZIP package.

All generation happens in the browser. The app does not send API requests, persist input, or upload endpoint/header/body values.

## VuGen notes

Create a VuGen script in an installation that supports `web_rest`, then replace the matching source files with the files in the ZIP. Add parameterization, correlation, runtime settings, and secret handling appropriate to your test before load testing. VuGen syntax and supported options can vary by version; validate the generated source in your installation.
