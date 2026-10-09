# Changelog

Todas as mudanças relevantes deste sistema, no formato
[Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/), com versões [SemVer](https://semver.org/lang/pt-BR/).

## [Não publicado]

### Corrigido

- Wiki como fonte oficial, cobertura funcional completa, navegação e matriz rastreável; Big Bang 2.0.1 oficial e retirada da ponte de validação antiga. README aponta à Wiki, Discussions e painéis públicos de leitura. Artefato publicado preservado, sem nova versão do sistema.
- Documentação atual da produção v0.3.2, com recibos da CI/candidata/assinatura/SBOM/homologação e promoção
  dos mesmos bytes; screenshot real e limites do ensaio Android emulado (#84). Sem nova versão do APK.

## [0.3.2] - 2026-10-07

### Adicionado

- Runbooks de entrega do APK, retorno de versão compatível, incidente e assinatura/custódia/recuperação/rotação;
  inventário dos dados locais, compartilhamento e backup das fotos (#71).

### Corrigido

- Teclado e D-pad para enquadrar e ajustar o zoom do visor (#77)
- Incluir dependências Android no SBOM da candidata (#78)
- Limitar imagem decodificada ao teto de resolução da tela (#82)
- Documentação da resolução da imagem decodificada, redução de imagens grandes e cobertura mínima de 80% (#71).

## [0.3.1] - 2026-10-05

### Corrigido

- Rótulos dos botões de Código lido em uma linha (#61) (#62)
- Ícone próprio do app (#64) (#65)

## [0.3.0] - 2026-10-05

### Adicionado

- Ler QR e código de barras pela tela inicial e pelo visor (#56)
- Leitor de QR e códigos de barras com ZXing e regra de links (#51)
- Leitor de QR code e código de barras (13 formatos), pela tela inicial ou pelo enquadramento do visor, com Copiar,
  Compartilhar e Abrir link.

### Segurança

- Só endereços http/https podem ser abertos, e só por toque; outros esquemas (javascript:, intent://, file://…)
  nunca são abertos.

## [0.2.0] - 2026-10-05

### Adicionado

- Obturador, flash e tela Foto salva (#53)
- Gravar a foto sem permissão de armazenamento (#52)
- Recorte da foto e caso de uso do obturador (#50)
- Obturador no visor: a foto é exatamente o que o visor mostra, na resolução da imagem, salva na galeria
  (Pictures/ScreenFakeCam) no Android 10 ou mais novo, ou onde o usuário escolher no Android 8 e 9.
- Tela "Foto salva" com Compartilhar e Tirar outra; atalho "Última" no visor.

## [0.1.0] - 2026-10-04

### Adicionado

- Escolher imagem e visor com zoom e arraste (#28)
- Enquadramento do visor (zoom 1×–4× e posição) (#27)
- Projeto Android mínimo com tema e tela inicial (#26)
- Tela inicial com o botão "Escolher imagem", que abre o seletor de fotos do Android.
- Visor com a imagem escolhida parada, zoom de 1× a 4× (botões e pinça), arraste para enquadrar e grade de terços.

### Segurança

- O app não pede internet, acesso amplo ao armazenamento nem câmera, e não guarda cópia das imagens.

## Manutenção documental · 09/10/2026

- Big Bang 2.0.0 instalado pelo pacote oficial; modo Flash autorizado.
- Proposta canônica da Wiki, matriz funcional, links de comunidade e README breve no PR #95.
- Aplicativo 0.3.2 e seus artefatos publicados preservados; não é uma nova versão do binário.
