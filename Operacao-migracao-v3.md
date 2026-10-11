# Operação — Migração Big Bang v3.0.0 (Parte 1: Configuração)

Registro da adoção guiada da v3 (`bb migrate`) no repositório `screenfakecam`, sob a issue [Big Bang #259](https://github.com/BrunodosSantosVaz/big-bang/issues/259).

A atualização oficial do framework para 3.0.0 foi entregue pelo [PR #98](https://github.com/BrunodosSantosVaz/screenfakecam/pull/98). Aplicativo permanece v0.3.2, framework instalado 3.0.0. A correção de [#292](https://github.com/BrunodosSantosVaz/big-bang/issues/292) está na develop do framework, commit `0eadd0810229c2884ad4692a299a4968f372d9f4`; o dono autorizou executar seu CLI externamente com `--root`. Isso não altera `.bigbang/` do consumidor.

## Parte config

Converte as chaves de `bigbang.toml` para o inglês canônico v3, explicitando `workflow.model = "epic-branch"`, `board.model = "three-boards"` e `board.labels = "legacy"`. Modo Flash, painéis 22/23/24, perfil compilado Android e comandos permanecem idênticos. Remove integralmente as três linhas da citação herdada do framework em `AGENTS.md` e preserva o bloco gerado e a seção Projeto. `bb generate` confirmou camada gerada em dia.

Foi simulado previamente com `bb migrate config --dry-run` (e ensaiado com `--dry-run --snapshot`), gerando o plano de migração sem aplicar alterações:
```json
{
  "changes": [
    "bigbang.toml com os nomes em inglês (comportamento igual: epic-branch e três painéis)",
    "AGENTS.md sem o trecho do próprio framework herdado na Fundação"
  ],
  "next": "rode bb generate, abra o PR e, depois do merge, bb migrate board",
  "part": "config"
}
```

A escrita real executou `bb migrate config --snapshot` com arquivo dedicado e protegido (`part1-config-apply.json`). A comparação semântica das configurações passou; a verificação da árvore `.bigbang/` confirmou ausência de mudanças.

A volta foi testada localmente com o snapshot real: `bb migrate config --rollback --snapshot` restaurou `bigbang.toml` e `AGENTS.md` exatamente aos bytes de origem. Se a parte já estiver mesclada, a volta exige novo PR revisado; não se usa reset, force ou exclusão de tags.

A documentação funcional de `SCREEN-10` e a matriz de rastreabilidade foram revistas e atualizadas para refletir a configuração normalizada e os novos hashes. A Wiki é proposta em branch dedicada; Claude publica a documentação oficial.

## Próximas partes e limites

Board, workflow, labels e autonomous serão executados sequencialmente em PRs próprios, sob a branch `framework/v3.0.0` autorizada pelo dono para compatibilidade com o fluxo legado pré-migração de workflow. Cada etapa exige simulação, snapshot separado, volta testada e PR revisado antes da seguinte.
