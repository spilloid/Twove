# Twove 1.2.2

The WebAssembly demo image now uses a digest-pinned nginx 1.31.11 Alpine runtime.
Rebuild and recreate the container to pick up the runtime change. Existing
standalone game files and native applications do not require conversion.

The web image check builds the three demos, validates nginx configuration,
fetches every HTML, JavaScript, data and WebAssembly file over loopback and
checks each WebAssembly module and its response type.
