# Atualização do framework para Big Bang 3.0.0

## Estado e escopo

Proposta no [PR #98](https://github.com/BrunodosSantosVaz/screenfakecam/pull/98), parte do [piloto #259](https://github.com/BrunodosSantosVaz/big-bang/issues/259). A dependência oficial passa de 2.0.1 para 3.0.0; a aplicação continua v0.3.2. Permanecem Flash, epic-branch, perfil compilado Android, comandos da aplicação, labels legadas e painéis 22/23/24. A atualização isolada não ativa grouping nem autonomous.

## Documentação funcional

O atualizador preservou o manifesto do projeto, mas a regeneração mudou 28 fontes cobertas por [SCREEN-10](Funcionalidade-10). O bloqueio foi reproduzido por `bb docs validate` e pela CI documental; [#259](https://github.com/BrunodosSantosVaz/big-bang/issues/259) acompanha a execução do piloto e [#291](https://github.com/BrunodosSantosVaz/big-bang/issues/291) acompanha o achado no framework. A proposta revisa o fluxo e os limites da atualização antes de renovar os hashes; não dispensa nem enfraquece o check.

## Evidências de verificação

O atualizador oficial conferiu SHA-256 e atestação da release 3.0.0. No clone local, a suíte de testes de unidade e aceite em Kotlin, linters e checagens arquiteturais passaram com sucesso, e `bb verificar` foi aprovado. Esses resultados verificam a integração da aplicação; não representam nova homologação ou publicação em produção. A suíte interna do framework é evidência separada de sua release oficial.

O SHA final, a CI e a revisão independente ficam no PR #98. A proposta documental é enviada com `bb docs write` e `bb docs propose`; o manifesto fixa base e commit da Wiki. A publicação oficial será feita pelo Claude após a revisão e o merge, sem force e conferindo o HEAD concorrente.

## Snapshot e volta

Antes da atualização foram preservados configuração, AGENTS, manifesto, controles, labels, os 42 cartões dos painéis 22/23/24, variáveis públicas, metadados de segredos e um bundle das refs, em diretório local protegido cujo identificador está na issue #259. Nenhum valor de segredo foi lido ou incluído.

A volta foi planejada e ensaiada, permitindo restaurar exatamente a develop original caso necessário. Se a atualização já estiver mesclada, a reversão precisa de PR revisado e CI; não se usa reset, force ou remoção de tags.

## Próximas partes do piloto

Depois do merge revisado desta atualização: config → board → workflow → labels, com um PR por parte, dry-run, snapshot próprio e volta em ordem inversa. O quadro antigo não é arquivado pela IA. Produção continua exigindo aprovação do dono no ambiente; PROJECT_TOKEN será fornecido pelo dono fora da conversa. A migração deve parar se aparecer divergência.
