# Visor, estados e teclado

Código documentado `84dad435d16e169d16721bec724ca3ac1c6c3069`. Requisitos: RN-0001, RN-0002, RN-0004, RN-0005.

## Finalidade

Exibir enquadramento com controles de zoom, arraste e captura acessíveis pelo toque e teclado.

## Atores

ViewfinderViewModel guarda imagem, framing, estados de carga e salvamento; ViewfinderScreen recebe ações e exibe controles.

## Pré-condições

Imagem carregada e dimensões do visor válidas. Teclas de enquadramento só operam quando a área do visor tem foco.

## Fluxo principal

Ao selecionar imagem, carrega sem bloquear UI; onViewSize cria framing e mantém zoom ao redimensionar. Gestos ou setas deslocam, mais/menos alteram zoom; obturador inicia salvamento.

## Validações

Somente eventos KeyDown e sem Ctrl/Alt/Meta alteram framing. Tab continua navegando controles nativos; foco visível identifica a área ativa.

## Alternativas e erros

Imagem inválida mostra erro. Falha ao salvar mantém visor e permite nova tentativa. close remove imagem/framing; não é um histórico permanente de fotos.

## Permissões

Controles operam a imagem escolhida sem permissão de câmera ou armazenamento geral. Ações de capturar e ler são explícitas.

## Resultados

Usuário vê loading, saving, saveFailed e foto anterior quando disponível. Testes Robolectric/Compose cobrem teclado; auditoria física ampla com TalkBack permanece não comprovada.

## Fontes e evidências

- [app/src/main/java/io/github/brunodossantosvaz/screenfakecam/ui/ViewfinderScreen.kt](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/java/io/github/brunodossantosvaz/screenfakecam/ui/ViewfinderScreen.kt)
- [app/src/main/java/io/github/brunodossantosvaz/screenfakecam/ui/ViewfinderViewModel.kt](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/java/io/github/brunodossantosvaz/screenfakecam/ui/ViewfinderViewModel.kt)
- Cenário existente `app/src/test/java/io/github/brunodossantosvaz/screenfakecam/ui/ViewfinderKeyboardTest.kt:ViewfinderKeyboardTest`.

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.
