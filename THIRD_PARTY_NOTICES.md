# Third-party notices -- WeDX Hospitality Studio for Windows

The notices of the studio and of its Windows package follow. The installed program also carries
`third-party-notices.txt` with a table of every bundled distribution and their license files in
`licenses\`.

---

# Third-Party Notices -- WeDX Hospitality Studio

WeDX Hospitality Studio itself is licensed under the PolyForm Noncommercial License 1.0.0 (`LICENSE`); companies need a
commercial license (`LICENSE-COMMERCIAL.md`, `NOTICE.md`). It uses the following
third-party components under their own licenses. Versions are those of `uv.lock`.

| Component | Version | License | Use |
|---|---|---|---|
| Dear ImGui Bundle (imgui-bundle), incl. Dear ImGui, hello_imgui, ImPlot, imgui-node-editor, portable-file-dialogs | 1.93.0 | MIT | GUI, chart, node editor, file dialogs |
| Font Awesome 6 Free Solid (shipped inside imgui-bundle) | 6 | SIL OFL 1.1 (font) | Button icons |
| Noto Sans JP (bundled in `wedx_hospitality_studio/assets/fonts`) | Regular | SIL OFL 1.1 (`NotoSansJP-LICENSE-OFL.txt`) | Text font |
| Apache Arrow (pyarrow) | 26.0.1 | Apache-2.0 | Parquet tables |
| NumPy | 2.5.4 | BSD-3-Clause | Arrays for the chart |
| tzdata | 2026.6 | Apache-2.0 | IANA time zones |
| rdflib (with pyparsing) | 7.6.0 (3.3.3) | BSD-3-Clause (MIT) | RDF, TriG, SPARQL 1.1 |
| owlrl | 7.6.2 | W3C Software and Document License | OWL 2 RL closure |
| other transitive packages | see uv.lock | MIT / BSD / Apache-2.0 / PSF | runtime support |

Development only (not part of the app): pytest (MIT), ruff (MIT), PyYAML (MIT).

---

## Notes of the Windows package

- The program is frozen with PyInstaller (GPL-2.0-or-later with the bootloader exception, which allows a frozen
  program under any license). Its bootloader is part of `WeDXHospitalityStudio.exe`.
- The Microsoft Visual C++ runtime DLLs next to Python (`_internal/msvcp140*.dll`, `vcruntime140*.dll`) are
  redistributable files of the Microsoft Visual C++ Redistributable, shipped under its license terms.
- Apache Arrow (pyarrow) ships its own native libraries (Arrow, Parquet and their dependencies) inside
  `_internal/pyarrow`; their notices are in `licenses/pyarrow/`.
- The window icon and the installer images are the WeDX Hospitality Studio logo (all rights reserved, not under the
  PolyForm Noncommercial License of the software).
