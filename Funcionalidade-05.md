# Foto salva, compartilhamento e navegação

Código documentado `84dad435d16e169d16721bec724ca3ac1c6c3069`. Requisitos: RN-0003, RN-0005, RN-0007.

## Finalidade

Confirmar salvamento e permitir compartilhar a foto ou voltar para outro enquadramento.

## Atores

MainActivity integra seletor, Save As e navegação; SavedPhotoScreen mostra última foto e ações do sistema.

## Pré-condições

Foto foi salva e ViewfinderViewModel tem lastPhoto. Imagem de prévia é recarregada pela URI salva.

## Fluxo principal

Tela Foto salva apresenta prévia, data e hora dd/MM/yyyy, HH:mm em pt-BR e ações Compartilhar/Tirar outra. ACTION_SEND image/jpeg concede leitura somente da URI enviada ao aplicativo escolhido.

## Validações

Formato brasileiro é independente do idioma do telefone; horário usa fuso local do sistema. Voltar segue fluxo de origem entre resultado, visor e início.

## Alternativas e erros

Prévia pode ser indisponível após gravação e não implica nova captura. Fechar visor não apaga arquivo salvo; última foto é estado de sessão, sem catálogo persistente próprio.

## Permissões

Compartilhamento depende de ação da pessoa e permissões temporárias de leitura. Aplicativos de destino têm políticas e acesso próprios.

## Resultados

Foto permanece na galeria ou destino escolhido; o app não tem conta, nuvem, feed de fotos ou sincronização.

## Fontes e evidências

- [app/src/main/java/io/github/brunodossantosvaz/screenfakecam/ui/MainActivity.kt](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/java/io/github/brunodossantosvaz/screenfakecam/ui/MainActivity.kt)
- [app/src/main/java/io/github/brunodossantosvaz/screenfakecam/ui/SavedPhotoScreen.kt](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/java/io/github/brunodossantosvaz/screenfakecam/ui/SavedPhotoScreen.kt)
- Cenário existente `app/src/test/java/io/github/brunodossantosvaz/screenfakecam/ui/SavedPhotoScreenTest.kt:SavedPhotoScreenTest`.

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.
