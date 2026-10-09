# Arquitetura e integrações

Domínio Kotlin puro calcula framing e política de links. Aplicação declara portas PictureLoader, PhotoStore e CodeReader. Infraestrutura implementa Android ContentResolver/MediaStore/ZXing; UI Compose chama portas e domínio. ScreenFakeCamApp é a composição concreta.

```mermaid
flowchart LR
 Pessoa --> Compose
 Compose --> Aplicacao
 Aplicacao --> Dominio
 Aplicacao --> Portas
 Portas --> Android
 Portas --> ZXing
```

- [conteineres](Historico-docs-arquitetura-conteineres)
- [contexto](Historico-docs-arquitetura-contexto)
- [inventario](Historico-docs-dados-inventario)

Decisões técnicas e justificativas estão em [Histórico](Historico); diagramas históricos preservam o contexto de cada decisão, com processamento offline de imagem como estado atual.

## Visão arc42 enxuta

### Objetivos e restrições

Imagem escolhida funciona como visor offline; salva uma foto nova e lê códigos. Android 8+, Kotlin/Compose e ausência de permissões câmera/internet/armazenamento amplo são restrições. Não atua como câmera de outros aplicativos.

### Contexto e blocos

Pessoa escolhe URI pelo seletor Android; UI Compose coordena domínio Framing e portas da aplicação. ContentResolver e MediaStore são adaptadores Android; ZXing é leitor local. Outros aplicativos só recebem URI/texto por ação de compartilhar ou abrir link.

### Fluxos relevantes em execução

Seleção carrega imagem amostrada em IO, cria framing, gestos alteram estado imutável e obturador exporta região. Leitura converte região em pixels em background e mostra Found/NotFound. Salvamento MediaStore elimina inserção parcial em falha.

### Distribuição e operação

APK assinado é distribuído por release GitHub, sem serviço de backend. Build Gradle estrito mantém lockfile e SBOM. Dados são bitmap em memória e foto no destino Android; não há banco a migrar ou servidor a recuperar.

### Conceitos transversais e qualidade

Validação nas fronteiras, contratos tipados, identidade aprovada, sem segredo no código e testes por camada. Flash concentra execuções e não desliga scanners, revisão ou documentação. Wiki fixa SHA próprio e SHA de código; publicação sem force protege concorrência. Cobertura80% domínio/aplicação, lint/tipos/arquitetura e CI do SHA continuam ativos.

### Decisões e riscos

ADRs registram imagem offline, captura manual e leitura local. Amostragem reduz resolução; EXIF espelhado não é tratado; não há contrato explícito de cancelamento concorrente de leitura; app externo pode acessar conteúdo compartilhado. Auditoria física completa/TalkBack e custódia externa de assinatura não estão comprovadas.

Detalhes de cada fluxo e cenários reais estão em [Funcionalidades](Funcionalidades); diagramas C4 e histórico permanecem acessíveis acima.
