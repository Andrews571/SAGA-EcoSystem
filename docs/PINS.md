# Pins verificados

> Gerado automaticamente por `engine.sh` a cada mudança de pin. **Não edite à mão.**
> Para regenerar: `bash kernel/checkpoint/pins_doc.sh > docs/PINS.md`.

- **Estável (good):** o que as builds normais e o Release usam. Muda quando um build completo com `pin_source=candidate` passa (o anterior vai pro `history`).
- **Candidato:** versão nova que já compilou e espera o build de boot (`pin_source=candidate`, run_mode=Build) que a promove.
- **Ruins:** quantos refs já falharam por culpa do gerenciador e são ignorados.
- **Confirmação:** `boot ✅` = promovido por build completo; `build` = pin antigo, só foi verificado por compilação.

## android14-6.1-lts

| Componente | Estável (good) | Candidato | Ruins | Confirmação | Data | Run |
|---|---|---|---|---|---|---|
| `resukisu` | [`6a9851e06e`](https://github.com/ReSukiSU/ReSukiSU/commit/6a9851e06ef5173af3f9b4c22231817bec5bb828) | — | 26 | build | 2026-11-29 | [46232497085](https://github.com/Andrews571/SAGA-Build/actions/runs/46232497085) |
| `susfs_resukisu` | [`84b95fd9aa`](https://gitlab.com/simonpunk/susfs4ksu/-/commit/84b95fd9aa1e653a8a876ccfb7ef47cff4e47586) | — | 11 | boot ✅ | 2026-12-11 | [48821442363](https://github.com/Andrews571/SAGA-Build/actions/runs/48821442363) |
| `sukisu` | [`0ca744a888`](https://github.com/SukiSU-Ultra/SukiSU-Ultra/commit/0ca744a88835144c58d8256ebb32c279edabfcde) | — | 0 | — | — | — |
| `sukisu_builtin` | [`4bec532dd4`](https://github.com/SukiSU-Ultra/SukiSU-Ultra/commit/4bec532dd447e2852aa8932afa768255350c103a) | — | 20 | build | 2026-11-15 | [43770130885](https://github.com/Andrews571/SAGA-Build/actions/runs/43770130885) |
| `susfs_sukisu` | [`84b95fd9aa`](https://gitlab.com/simonpunk/susfs4ksu/-/commit/84b95fd9aa1e653a8a876ccfb7ef47cff4e47586) | [`fda3dab6d5`](https://gitlab.com/simonpunk/susfs4ksu/-/commit/fda3dab6d5a65fbd7e883760d49c311bdf8313d9) | 23 | boot ✅ | 2026-12-11 | [48821442363](https://github.com/Andrews571/SAGA-Build/actions/runs/48821442363) |
| `ksunext_susfs_fork` | [`1751afeabd`](https://github.com/pershoot/KernelSU-Next/commit/1751afeabd88ff811e0ab0f32e475e1dff342a82) | [`6f53fa665f`](https://github.com/pershoot/KernelSU-Next/commit/6f53fa665f1cc6f1fef4306c9c1d502cc7931f4b) | 3 | boot ✅ | 2026-12-11 | [48856210628](https://github.com/Andrews571/SAGA-Build/actions/runs/48856210628) |
| `susfs_ksunext` | [`c6ebd6b707`](https://gitlab.com/pershoot/susfs4ksu/-/commit/c6ebd6b7077e7496174d3ff1532d4f1623fd8d19) | [`5dd098a227`](https://gitlab.com/pershoot/susfs4ksu/-/commit/5dd098a227859da9c9ba8e739379f99e0ab3e1a2) | 6 | boot ✅ | 2026-12-11 | [48856210628](https://github.com/Andrews571/SAGA-Build/actions/runs/48856210628) |
