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
| `resukisu` | [`6a9851e06e`](https://github.com/ReSukiSU/ReSukiSU/commit/6a9851e06ef5173af3f9b4c22231817bec5bb828) | [`5a0e8dd6cb`](https://github.com/ReSukiSU/ReSukiSU/commit/5a0e8dd6cbfe62690d8060a3c3e98d35fe686eac) | 26 | build | 2026-11-29 | [46232497085](https://github.com/Andrews571/SAGA-Build/actions/runs/46232497085) |
| `susfs_resukisu` | [`84b95fd9aa`](https://gitlab.com/simonpunk/susfs4ksu/-/commit/84b95fd9aa1e653a8a876ccfb7ef47cff4e47586) | [`7489a21154`](https://gitlab.com/simonpunk/susfs4ksu/-/commit/7489a211543e2a2b22f95d3c2f971ba642ecbe31) | 11 | boot ✅ | 2026-12-11 | [48821442363](https://github.com/Andrews571/SAGA-Build/actions/runs/48821442363) |
| `sukisu` | [`0ca744a888`](https://github.com/SukiSU-Ultra/SukiSU-Ultra/commit/0ca744a88835144c58d8256ebb32c279edabfcde) | — | 0 | — | — | — |
| `sukisu_builtin` | [`4bec532dd4`](https://github.com/SukiSU-Ultra/SukiSU-Ultra/commit/4bec532dd447e2852aa8932afa768255350c103a) | — | 20 | build | 2026-11-15 | [43770130885](https://github.com/Andrews571/SAGA-Build/actions/runs/43770130885) |
| `susfs_sukisu` | [`fda3dab6d5`](https://gitlab.com/simonpunk/susfs4ksu/-/commit/fda3dab6d5a65fbd7e883760d49c311bdf8313d9) | [`7489a21154`](https://gitlab.com/simonpunk/susfs4ksu/-/commit/7489a211543e2a2b22f95d3c2f971ba642ecbe31) | 23 | boot ✅ | 2026-12-14 | [49419114519](https://github.com/Andrews571/SAGA-Build/actions/runs/49419114519) |
| `ksunext_susfs_fork` | [`8e0a859020`](https://github.com/pershoot/KernelSU-Next/commit/8e0a85902089c13685f1f99a8753a0c8398221d9) | [`404c1bbaf6`](https://github.com/pershoot/KernelSU-Next/commit/404c1bbaf6af51b57ef3d03fe00a4aec7f1e2796) | 3 | build | 2026-12-16 | [49753556014](https://github.com/Andrews571/SAGA-Build/actions/runs/49753556014) |
| `susfs_ksunext` | [`5dd098a227`](https://gitlab.com/pershoot/susfs4ksu/-/commit/5dd098a227859da9c9ba8e739379f99e0ab3e1a2) | [`11a98915f8`](https://gitlab.com/pershoot/susfs4ksu/-/commit/11a98915f8273cc5f4e2e680b791db7886432551) | 6 | boot ✅ | 2026-12-14 | [49419114519](https://github.com/Andrews571/SAGA-Build/actions/runs/49419114519) |
