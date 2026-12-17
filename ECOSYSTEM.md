# SAGA-EcoSystem

Repositório **privado** que concentra os ativos sensíveis do ecossistema de builds
do kernel SAGA. Ele é consumido pelo **motor** de builds (repo público
`Andrews571/SAGA-Build`), que roda os workflows e publica releases.

Este repo **não compila nada por conta própria** (exceto os workflows de
sincronização da fonte do kernel, ver abaixo). Ele é fonte de dados e patches.

## Layout (contrato)

| Caminho | Conteúdo | Consumido por |
|---|---|---|
| `kernel/addons/` | Perfis de addons (Malachite etc.) aplicados na build | Motor (`SAGA_PATCH_DIR` aponta aqui) |
| `kernel/core/` | Defconfig e patches centrais do SAGA | Motor (download/make) |
| `kernel/config/` | Configurações por variante (LTO, tick, etc.) | Motor (download/make) |
| `kernel/catchup-resolutions/` | Correções de conflito do catch-up upstream | Motor (kernel-source sync) |
| `kernel/android14-6.1-lts/` | Pin manifest (`manifest.json`) + PINS.md dos gerenciadores root | Motor + Pin Scout (leitura **e** escrita de pins) |
| `kernel/branding.sh` | Identidade de branding da build | Motor (packaging) |
| `kernel/pgo-profiles/` | Perfis PGO (`vmlinux.profdata` indexado + `alt/` alternativos + `vmlinux.profraw`; aceita `*.profraw[.gz]` e `vmlinux.afdo`) | Motor (addon `pgo`; a branch do EcoSystem usada é a homônima da branch do motor: build pela `test-addons-profile-v2` do motor lê esta branch; build pela `main` lê a `main`) |
| `docs/` | Documentação técnica do kernel | Referência |
| `.github/workflows/kernel-source.yml` | Catch-up upstream da fonte do kernel | Roda **aqui** no EcoSystem |
| `.github/workflows/mirror-reference.yml` | Espelhamento de referência da fonte | Roda **aqui** no EcoSystem |

## O que NÃO mora aqui

- `kernel/checkpoint/` — engine do Pin Scout e classificação de falhas: fica no
  motor (SAGA-Build público). Lê e escreve o manifest que está aqui.
- Workflows de build, empacotamento e publicação: ficam no motor.
- Script de manutenção das branches de teste do motor: fica no motor.

## Branches

- `main` — linha estável. Usada por builds disparados pela branch `main` (ou qualquer
  outra que não seja a `test-addons-profile-v2`) do motor.
- `test-addons-profile-v2` — testes de perfis de addons/PGO, incluindo o perfil cru
  `kernel/pgo-profiles/vmlinux.profraw` (10,2 MB; coletado no aparelho e ainda sem `.profdata`
  indexado). Usada por builds disparados pela branch homônima `test-addons-profile-v2` do
  motor (env `ECOSYSTEM_REF` do `build.yml`). O restante do conteúdo acompanha a `main`.

## Regras

- Nunca comitar tokens ou segredos. Autenticação de CI usa o secret
  `PERSONAL_TOKEN`/`KERNEL_SYNC_TOKEN` injetado como header HTTP, nunca na URL.
- Commits em inglês, estilo `tipo: resumo`.
- Escrita de pins (Pin Scout) acontece na branch padrão deste repo via commit
  automático do workflow do motor.
