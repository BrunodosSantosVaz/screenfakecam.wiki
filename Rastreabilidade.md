# Rastreabilidade e cobertura documental

Aplicativo **0.3.2**, framework **3.0.0**. Código `6fd89fcc88c156d5ec092de4c1421838325e7bc5`. Inventário de **68 fontes** e **10 funcionalidades/módulos**, todos relacionados abaixo. Hashes de fontes são prefixados SHA-256 no manifesto. A revisão independente e a CI do PR confirmam conteúdo e execução; contar páginas não é prova de entrega.

| Funcionalidade | Requisito/regra | Página oficial | Cenário existente | Commit |
| --- | --- | --- | --- | --- |
| SCREEN-01 — Seleção de imagem e composição | RN-0001, RN-0003 | [Fluxo completo](Funcionalidade-01) | `app/src/test/java/io/github/brunodossantosvaz/screenfakecam/infrastructure/AndroidPictureLoaderTest.kt:AndroidPictureLoaderTest` | `84dad435d16e169d16721bec724ca3ac1c6c3069` |
| SCREEN-02 — Enquadramento, zoom e arraste | RN-0001, RN-0002, RN-0004 | [Fluxo completo](Funcionalidade-02) | `app/src/test/java/io/github/brunodossantosvaz/screenfakecam/domain/FramingTest.kt:zoomStaysBetweenOneAndFour` | `84dad435d16e169d16721bec724ca3ac1c6c3069` |
| SCREEN-03 — Visor, estados e teclado | RN-0001, RN-0002, RN-0004, RN-0005 | [Fluxo completo](Funcionalidade-03) | `app/src/test/java/io/github/brunodossantosvaz/screenfakecam/ui/ViewfinderKeyboardTest.kt:ViewfinderKeyboardTest` | `84dad435d16e169d16721bec724ca3ac1c6c3069` |
| SCREEN-04 — Captura e gravação de foto | RN-0003, RN-0004, RN-0005 | [Fluxo completo](Funcionalidade-04) | `app/src/test/java/io/github/brunodossantosvaz/screenfakecam/infrastructure/AndroidPhotoStoreTest.kt:savesTheRegionAsANewJpegWhereTheUserChose` | `84dad435d16e169d16721bec724ca3ac1c6c3069` |
| SCREEN-05 — Foto salva, compartilhamento e navegação | RN-0003, RN-0005, RN-0007 | [Fluxo completo](Funcionalidade-05) | `app/src/test/java/io/github/brunodossantosvaz/screenfakecam/ui/SavedPhotoScreenTest.kt:SavedPhotoScreenTest` | `84dad435d16e169d16721bec724ca3ac1c6c3069` |
| SCREEN-06 — Leitura offline de QR e códigos | RN-0006 | [Fluxo completo](Funcionalidade-06) | `app/src/test/java/io/github/brunodossantosvaz/screenfakecam/infrastructure/ZxingCodeReaderTest.kt:ZxingCodeReaderTest` | `84dad435d16e169d16721bec724ca3ac1c6c3069` |
| SCREEN-07 — Resultado e política de links | RN-0006, RN-0007 | [Fluxo completo](Funcionalidade-07) | `app/src/test/java/io/github/brunodossantosvaz/screenfakecam/domain/LinkPolicyTest.kt:LinkPolicyTest` | `84dad435d16e169d16721bec724ca3ac1c6c3069` |
| SCREEN-08 — Tema, recursos e acessibilidade | RN-0003, RF-DESIGN | [Fluxo completo](Funcionalidade-08) | `app/src/test/java/io/github/brunodossantosvaz/screenfakecam/ui/LauncherIconTest.kt:LauncherIconTest` | `84dad435d16e169d16721bec724ca3ac1c6c3069` |
| SCREEN-09 — Build, contratos e distribuição | RF-ENTREGA | [Fluxo completo](Funcionalidade-09) | `app/src/test/java/io/github/brunodossantosvaz/screenfakecam/infrastructure/ReleaseDependencyLockTest.kt:ReleaseDependencyLockTest` | `84dad435d16e169d16721bec724ca3ac1c6c3069` |
| SCREEN-10 — Esteira, manutenção e documentação pública | RF-ENTREGA | [Fluxo completo](Funcionalidade-10) | `.bigbang/tests/test_bb_gerar.py:test_composicao_compilado_sem_alvo`<br>`.bigbang/tests/test_wiki.py:test_cli_proposal_review_and_publication_preserve_original_until_confirmed`<br>`.bigbang/tests/test_wiki.py:test_new_implemented_module_without_documentation_blocks_delivery`<br>`.bigbang/tests/test_wiki.py:test_concurrent_owner_change_is_preserved_and_publication_rejected`<br>`.bigbang/tests/test_community_public.py:test_anonymous_reader_cannot_edit_public_board`<br>`.bigbang/tests/test_flash.py:test_structural_changes_run_complete_suite`<br>`.bigbang/tests/test_faxina.py:test_apaga_o_que_terminou_e_avisa_o_resto` | `6fd89fcc88c156d5ec092de4c1421838325e7bc5` |

## Inventário e exclusões

As raízes incluem toda implementação do sistema, recursos, scripts, contratos, build, configuração e Actions geradas. Novas fontes nessas raízes sem rastreio bloqueiam entrega. Testes são evidências separadas; Markdown histórico não é módulo. A camada .bigbang é uma dependência oficial versionada, com sua [matriz própria](https://github.com/BrunodosSantosVaz/big-bang/wiki/Rastreabilidade) e [release 3.0.0](https://github.com/BrunodosSantosVaz/big-bang/releases/tag/v3.0.0). Sua integração local, configuração e Actions são inventariadas aqui.

## Como conferir

`bb documentacao inventario` lista fontes e hashes. `bb documentacao validar --publicada --comunidade` exige conteúdo, rastreabilidade, links, HEAD oficial e comunidade. Atualizar só o hash sem rever comportamento não é permitido. Os testes citados existem; resultado atual é responsabilidade da CI do SHA entregue.

A proposta da Wiki tem Git próprio, base fixada, branch de revisão e publicação por fast-forward. Mudança concorrente bloqueia publicação, sem força ou perda de conteúdo. Originais só são retirados após confirmar HEAD oficial. Identificação de commits do código e da Wiki consta no manifesto e no PR.

A atualização para 3.0.0 altera as fontes geradas de SCREEN-10. Seus links e hashes foram revistos contra a árvore do PR #98; as demais funcionalidades preservam fontes e evidências anteriores. O histórico da matriz não é substituído por alegações de nova execução do artefato. A revisão independente desta proposta ainda está pendente.


A parte config do piloto revisa `AGENTS.md` e `bigbang.toml` em SCREEN-10; os dois hashes foram renovados no manifesto após conferir a normalização para chaves em inglês e a remoção completa da citação do framework, preservando fontes e evidências da aplicação.
