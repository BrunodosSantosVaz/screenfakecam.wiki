# ADR-0006-wiki-publica-e-flash · Wiki pública e manutenção

## Decisão e origem

Dono solicitou centralização integral da documentação de repositórios públicos na GitHub Wiki, com cobertura do código real, revisão independente, publicação confirmada e preservação dos procedimentos privados. Também autorizou Flash nos três projetos. Esta decisão não introduz dependência de execução.

## Implementação

Instalar release oficial Big Bang 2.0.0, preservar configuração e artefato 0.3.2, propor e revisar Wiki em branch própria, publicar por fast-forward e só depois retirar documentos antigos. README permanece entrada breve; contratos, recursos, instruções IA, licenças e templates ficam no código.

## Consequências

Históricos de código e Wiki são separados e fixados no manifesto. Concorrência bloqueia publicação; cobertura ou links incompletos bloqueiam entrega, inclusive Flash. Painéis públicos recebem somente leitura; Discussions tem post inicial idempotente. Social preview pronto requer confirmação de upload.

## Evidência

Issue [#94](https://github.com/BrunodosSantosVaz/screenfakecam/issues/94), PR [#95](https://github.com/BrunodosSantosVaz/screenfakecam/pull/95), código `57179094f500dea3311c366f651c0a7de50658b9`. Framework instalado oficialmente; publicação e resultado da CI são registrados no ciclo, sem alegar etapas ainda não executadas.
