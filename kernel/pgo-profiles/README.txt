Coloque aqui os perfis PGO. Ver docs/PGO.md.
- vmlinux.profdata: perfil já indexado (llvm-profdata merge), usado direto no pgo_mode=use (é o padrão quando não há .profraw na pasta).
- *.profraw / *.profraw.gz: perfis crus (coletados no aparelho com o kernel -PGOGEN). O CI funde todos + o vmlinux.profdata num profdata indexado antes do -fprofile-use.
- alt/: perfis alternativos para escolher via input pgo_profile (ex: alt/p1-only.profdata). pgo_profile também aceita um .profraw[.gz] (o CI converte).
- vmlinux.afdo: perfil de amostragem para pgo_mode=autofdo_use.
