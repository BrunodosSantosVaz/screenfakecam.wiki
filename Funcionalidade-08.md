# Tema, recursos e acessibilidade

Código documentado `84dad435d16e169d16721bec724ca3ac1c6c3069`. Requisitos: RN-0003, RF-DESIGN.

## Finalidade

Manter identidade escura consistente, textos brasileiros e controles utilizáveis em telas pequenas.

## Atores

Theme define Tokens e tipografia; recursos Android fornecem textos e ícone adaptativo; componentes usam semântica Compose.

## Pré-condições

Contrato de design aprovado e Android 8+ com recursos declarados no manifest. Aplicação é identificada por package próprio.

## Fluxo principal

Tema aplica cores e espaços fixos; recursos de launcher têm camadas e fundo definidos. Componentes usam área mínima de toque, scroll e espaços seguros para barras do sistema.

## Validações

Ícone tem testes de recursos e tela de resultado evita cortar ações em largura 360 dp. Eventos de foco e liveRegion apresentam estados.

## Alternativas e erros

Tema dinâmico e modo claro não são implementados. Evidências de emulador e testes automáticos não substituem ensaio físico completo ou conformidade universal de acessibilidade.

## Permissões

Manifest não solicita internet, câmera nem acesso amplo a fotos. Interface usa somente capacidades explicitamente acionadas pelo usuário.

## Resultados

SVGs e CSS do kit permanecem contratos visuais necessários; screenshots da interface são publicados na Wiki. Design registra limitações e decisões, sem afirmar teste manual inexistente.

## Fontes e evidências

- [app/src/main/AndroidManifest.xml](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/AndroidManifest.xml)
- [app/src/main/java/io/github/brunodossantosvaz/screenfakecam/ui/theme/Theme.kt](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/java/io/github/brunodossantosvaz/screenfakecam/ui/theme/Theme.kt)
- [app/src/main/res/drawable/ic_launcher_foreground.xml](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/res/drawable/ic_launcher_foreground.xml)
- [app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml)
- [app/src/main/res/mipmap-anydpi-v26/ic_launcher_round.xml](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/res/mipmap-anydpi-v26/ic_launcher_round.xml)
- [app/src/main/res/values/ic_launcher.xml](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/res/values/ic_launcher.xml)
- [app/src/main/res/values/strings.xml](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/res/values/strings.xml)
- [docs/design/icone.svg](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/docs/design/icone.svg)
- [docs/design/logo.svg](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/docs/design/logo.svg)
- [docs/design/tokens.css](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/docs/design/tokens.css)
- Cenário existente `app/src/test/java/io/github/brunodossantosvaz/screenfakecam/ui/LauncherIconTest.kt:LauncherIconTest`.

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.
