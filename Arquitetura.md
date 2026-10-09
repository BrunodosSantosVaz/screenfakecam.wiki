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

Decisões técnicas e justificativas estão em [Histórico](Historico); diagramas históricos preservam o contexto de cada decisão, com SQLite ou imagem offline como estado atual.
