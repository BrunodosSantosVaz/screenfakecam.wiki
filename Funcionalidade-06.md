# Leitura offline de QR e códigos

Código documentado `84dad435d16e169d16721bec724ca3ac1c6c3069`. Requisitos: RN-0006.

## Finalidade

Reconhecer QR codes e códigos de barras a partir de uma imagem, com processamento local.

## Atores

Pessoa solicita leitura; CodeViewModel converte bitmap em pixels; CodeReader usa ZXing e retorna texto e formato.

## Pré-condições

Imagem foi escolhida; início usa imagem inteira, ação do visor usa somente visibleRegion do enquadramento.

## Fluxo principal

readNextPicture prepara leitura ao carregar. read extrai região limitada, reduz lado maior a 1.600 pixels e executa leitor em Dispatchers.Default; publica Found ou NotFound.

## Validações

Recorte fica dentro do bitmap; resultado mantém texto completo e formato ZXing. Não executa o conteúdo lido nem requisita rede.

## Alternativas e erros

Nenhum código reconhecido mostra alternativa de outra imagem ou enquadramento. clear remove outcome e espera de seleção; não existe contrato explícito de cancelamento de tarefa concorrente implementado.

## Permissões

Leitura usa somente imagem escolhida e não solicita câmera ou internet. Conteúdo do código é tratado como dado não confiável.

## Resultados

Permite copiar, compartilhar ou decidir abrir link na tela seguinte. Não garante reconhecimento de toda imagem ou todos os formatos em qualquer qualidade.

## Fontes e evidências

- [app/src/main/java/io/github/brunodossantosvaz/screenfakecam/application/CodeReader.kt](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/java/io/github/brunodossantosvaz/screenfakecam/application/CodeReader.kt)
- [app/src/main/java/io/github/brunodossantosvaz/screenfakecam/infrastructure/ZxingCodeReader.kt](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/java/io/github/brunodossantosvaz/screenfakecam/infrastructure/ZxingCodeReader.kt)
- [app/src/main/java/io/github/brunodossantosvaz/screenfakecam/ui/CodeViewModel.kt](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/java/io/github/brunodossantosvaz/screenfakecam/ui/CodeViewModel.kt)
- Cenário existente `app/src/test/java/io/github/brunodossantosvaz/screenfakecam/infrastructure/ZxingCodeReaderTest.kt:ZxingCodeReaderTest`.

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.
