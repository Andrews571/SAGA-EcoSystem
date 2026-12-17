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
| `susfs_sukisu` | [`fda3dab6d5`](https://gitlab.com/simonpunk/susfs4ksu/-/commit/fda3dab6d5a65fbd7e883760d49c311bdf8313d9) | — | 23 | boot ✅ | 2026-12-14 | [49419114519](https://github.com/Andrews571/SAGA-Build/actions/runs/49419114519) |
| `ksunext_susfs_fork` | [`8f41fd04a1`](https://github.com/pershoot/KernelSU-Next/commit/8f41fd04a15b639bdfe8424058631830a3635bf1) | [`8e0a859020`](https://github.com/pershoot/KernelSU-Next/commit/8e0a85902089c13685f1f99a8753a0c8398221d9) | 3 | boot ✅ | 2026-12-15 | [49465201865](https://github.com/Andrews571/SAGA-Build/actions/runs/49465201865) |
| `susfs_ksunext` | [`5dd098a227`](https://gitlab.com/pershoot/susfs4ksu/-/commit/5dd098a227859da9c9ba8e739379f99e0ab3e1a2) | [`c67553ba94`](https://gitlab.com/pershoot/susfs4ksu/-/commit/c67553ba94a0518af27c903a28c146c1ec26d990) | 6 | boot ✅ | 2026-12-14 | [49419114519](https://github.com/Andrews571/SAGA-Build/actions/runs/49419114519) |
