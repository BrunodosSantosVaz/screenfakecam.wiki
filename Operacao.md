# Operação, testes e recuperação

Distribuição oficial: APK assinado na release v0.3.2. Instalação exige Android 8+. Não há ambiente HTTP/Tsuru aplicável a este aplicativo. Recuperação de aplicativo usa release anterior assinada; fotos são arquivos do Android, não banco de backend.

- [README](Historico-docs-operacao-README)
- [assinatura](Historico-docs-operacao-assinatura)
- [entrega](Historico-docs-operacao-entrega)
- [framework-155](Historico-docs-operacao-framework-155)
- [incidente](Historico-docs-operacao-incidente)
- [voltar-versao](Historico-docs-operacao-voltar-versao)

## Manutenção atual do framework

Big Bang **3.0.0** instalado pelo atualizador oficial com verificação SHA-256 e atestação. PR [#98](https://github.com/BrunodosSantosVaz/screenfakecam/pull/98) e issue [#259](https://github.com/BrunodosSantosVaz/big-bang/issues/259) registram esta entrega. Modo **Flash** foi autorizado; testes permanecem escritos antes, rodados ao final, com suíte completa na mudança estrutural da esteira e antes de produção.

A página [Atualização Big Bang 3.0.0](Operacao-framework-300) registra o procedimento operacional, evidências locais de verificação, preservação de snapshot protegido e plano de volta da etapa.

Publicar sem release conserva versão e bytes do artefato. Executa-se simulação antes da publicação real autorizada, revisão independente e CI do SHA entregue. A Wiki precisa estar publicada e validada; nenhum scanner ou teste é desligado. Na finalização, apenas branches incorporadas e sem trabalho exclusivo são removidas.

Os recibos finais de CI/publicação são registrados na issue; referências históricas a v1.5.5 documentam a manutenção anterior e não o framework instalado agora. Não se presume novo ensaio físico, novo backup externo ou novo deploy do binário por atualizar documentação.

## Transição dos validadores concluída no código

As branches confiadas main e develop receberam o Big Bang 2.0.0 pela primeira etapa. A issue [#96](https://github.com/BrunodosSantosVaz/screenfakecam/issues/96) instala o pacote oficial 2.0.1 e remove as RNs locais e a tabela STACK transitórias, incluindo as exceções do manifesto. A Wiki foi confirmada antes da remoção; aliases, regras e testes de aceite permanecem íntegros. O validador confiado resolve esses documentos na Wiki fixada. Revisão, CI e publicação sem release continuam obrigatórias antes de encerrar a entrega.

## Piloto da v3 — configuração

A [migração guiada](Operacao-migracao-v3) normaliza a configuração para inglês v3 e mantém três painéis e epic-branch nesta parte. A alteração não publica artefato nem altera controles do GitHub. Cada etapa exige simulação, snapshot separado, volta testada e PR revisado antes da seguinte.
