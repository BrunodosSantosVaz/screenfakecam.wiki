# Operação, testes e recuperação

Distribuição oficial: APK assinado na release v0.3.2. Instalação exige Android 8+. Não há ambiente HTTP/Tsuru aplicável a este aplicativo. Recuperação de aplicativo usa release anterior assinada; fotos são arquivos do Android, não banco de backend.

- [README](Historico-docs-operacao-README)
- [assinatura](Historico-docs-operacao-assinatura)
- [entrega](Historico-docs-operacao-entrega)
- [framework-155](Historico-docs-operacao-framework-155)
- [incidente](Historico-docs-operacao-incidente)
- [voltar-versao](Historico-docs-operacao-voltar-versao)

## Manutenção atual do framework

Big Bang **2.0.0** instalado pelo atualizador oficial com verificação SHA-256 e atestação. PR [#95](https://github.com/BrunodosSantosVaz/screenfakecam/pull/95) e issue [#94](https://github.com/BrunodosSantosVaz/screenfakecam/issues/94) registram esta entrega. Modo **Flash** foi autorizado; testes permanecem escritos antes, rodados ao final, com suíte completa na mudança estrutural da esteira e antes de produção.

Publicar sem release conserva versão e bytes do artefato. Executa-se simulação antes da publicação real autorizada, revisão independente e CI do SHA entregue. A Wiki precisa estar publicada e validada; nenhum scanner ou teste é desligado. Na finalização, apenas branches incorporadas e sem trabalho exclusivo são removidas.

Os recibos finais de CI/publicação são registrados na issue; referências históricas a v1.5.5 documentam a manutenção anterior e não o framework instalado agora. Não se presume novo ensaio físico, novo backup externo ou novo deploy do binário por atualizar documentação.

## Ponte de compatibilidade do validador confiado

A branch de destino ainda executa o Big Bang 1.5.5 para julgar o PR de atualização. Esse código confiado lê RNs locais e a tabela de dependências de STACK.md; ele ainda não sabe resolver a Wiki. O commit [`c88b3aeb21bdbb8b5c84a7aa8f202376f23e2c86`](https://github.com/BrunodosSantosVaz/screenfakecam/commit/c88b3aeb21bdbb8b5c84a7aa8f202376f23e2c86) preserva somente esses contratos de entrada, explicitamente classificados no manifesto. A documentação oficial continua na Wiki. Nenhum portão é desligado ou substituído.

Depois da atualização oficial na main/develop, uma tarefa própria remove os contratos transitórios, pois o validador 2.0.0 lê os aliases da Wiki publicada. Essa remoção passa por PR, CI e revisão independente. RNs/aceites e artefato continuam inalterados. A migração só termina depois dessa segunda etapa; a presença temporária é declarada, não conclusão documental definitiva.
