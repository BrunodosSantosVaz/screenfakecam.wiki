# Seleção de imagem e composição

Código documentado `84dad435d16e169d16721bec724ca3ac1c6c3069`. Requisitos: RN-0001, RN-0003.

## Finalidade

Abrir uma imagem escolhida no seletor Android e usá-la como fonte local do visor.

## Atores

Pessoa escolhe a imagem; ScreenFakeCamApp compõe portas; ContentResolver fornece somente a URI autorizada.

## Pré-condições

Android 8 ou superior e imagem decodificável selecionada. Não solicita câmera, internet nem acesso geral ao armazenamento.

## Fluxo principal

PictureLoader lê dimensões sem decodificar pixels, calcula amostragem por potências de dois, decodifica em IO, aplica rotações EXIF de 90/180/270 graus e retorna Picture com dimensões decodificadas.

## Validações

Dimensões vazias recusam a imagem; amostragem usa divisão com arredondamento superior para respeitar o lado máximo, inclusive tamanhos ímpares.

## Alternativas e erros

URI inacessível ou arquivo inválido retorna null e mensagem de erro. Log registra tipo da exceção, não conteúdo da imagem. Orientações EXIF espelhadas não são tratadas pelo código atual.

## Permissões

Acesso é concedido pelo seletor do sistema para a imagem escolhida. Não existe upload, servidor, conta ou varredura da galeria.

## Resultados

Imagem fica em memória para enquadramento e leitura. A resolução pode ser reduzida; não se promete exportação com todos os pixels do arquivo original.

## Fontes e evidências

- [app/src/main/java/io/github/brunodossantosvaz/screenfakecam/ScreenFakeCamApp.kt](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/java/io/github/brunodossantosvaz/screenfakecam/ScreenFakeCamApp.kt)
- [app/src/main/java/io/github/brunodossantosvaz/screenfakecam/application/PictureLoader.kt](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/java/io/github/brunodossantosvaz/screenfakecam/application/PictureLoader.kt)
- [app/src/main/java/io/github/brunodossantosvaz/screenfakecam/infrastructure/AndroidPictureLoader.kt](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/java/io/github/brunodossantosvaz/screenfakecam/infrastructure/AndroidPictureLoader.kt)
- Cenário existente `app/src/test/java/io/github/brunodossantosvaz/screenfakecam/infrastructure/AndroidPictureLoaderTest.kt:AndroidPictureLoaderTest`.

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.
