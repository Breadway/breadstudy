# Third-party components

* Rust crates pinned in `Cargo.lock`, including `axum`, `sqlx` (with SQLite,
  public domain), `tokio` and `reqwest`, under MIT, Apache-2.0 and BSD
  licences.
* Python packages in `packaging/tts/requirements.txt`: `kokoro-onnx`
  (Apache-2.0; its model weights are distributed separately under their own
  terms), `numpy` (BSD-3-Clause and other permissive licences) and `soundfile`
  (BSD-3-Clause). They are installed at runtime and not vendored.
* `web/icons/icon-192.png` and `web/icons/icon-512.png` are original PWA icons
  created for this project.
