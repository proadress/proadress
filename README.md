# Hi, I'm Cloud

I build software for medical imaging research and connected devices. I also write tools that make everyday tasks easier, like turning a recorded lecture into a timestamp index and screenshots.

我做醫學影像研究工具和物聯網系統，也喜歡整理舊專案，讓下一個接手的人知道怎麼跑、怎麼驗證。

## Selected projects

- **[Medical imaging · Python](https://github.com/proadress/port-cath-carina-localization)** — Locate catheter tips and the carina on X-rays. The [reproducibility notes](https://github.com/proadress/port-cath-carina-localization/blob/main/REPRODUCIBILITY.md) explain what can be checked without patient data or trained weights.
- **[Class Notes · Rust](https://github.com/proadress/class-notes-rust)** — Turn a lecture video into audio, screenshots of slide changes, and a timestamp index. An independent Rust implementation inspired by [shellychen’s Class Notes](https://github.com/proadress/class-notes-rust/blob/main/CREDITS.md).
- **[Desktop Pet · Java](https://github.com/proadress/desktop-pet-java)** — A Swing desktop companion with plugins loaded through Java’s ServiceLoader.
- **[Seat occupancy · Arduino and FastAPI](https://github.com/proadress/stolencar-fastapi)** — A classroom prototype that sends one ultrasonic sensor’s readings to a web dashboard. Other seats are simulated.

## Open source

[Dify PR #49878](https://github.com/langgenius/dify/pull/49878) — I moved encoding detection off the gevent event loop so a slow detector would not block its own timeout. I added a regression test that checks the timeout and the next file read.
