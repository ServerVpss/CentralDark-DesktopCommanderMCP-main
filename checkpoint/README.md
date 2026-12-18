# Checkpoint de entrada — fork CentralDark DesktopCommanderMCP

Este arquivo é a entrada única de continuidade deste fork. **Não é um segundo ledger ativo.** O estado cumulativo, o roadmap e o checklist técnico do módulo permanecem no [checkpoint canônico MCP](https://github.com/ServerVpss/CentralDark/blob/main/CentralDark-Core/apps/modulos/checkpoint/mcp.md), com o [RASTRO #2236](https://github.com/ServerVpss/CentralDark/pull/2236). O PR equivalente deste fork registra seus próprios commits e evidências, com links de volta ao mesmo owner.

## Contrato permanente — !MCCC

Preservar intenção, último estado comprovado, um escritor por escopo, menor delta, teste, contraprova, falhas recuperáveis e continuidade. Aplicar a [Skill Mãe](https://github.com/ServerVpss/CentralDark/blob/main/CentralDark-Core/.agents/skills/centraldark-operational-method/SKILL.md), [RASTRO](https://github.com/ServerVpss/CentralDark/blob/main/CentralDark-Core/docs/ARQUITETURA/CENTRALDARK-TRIGGER-FABRIC/RASTRO.md) e [Segredo Agente Remoto](https://github.com/ServerVpss/CentralDark/blob/main/CentralDark-Core/.agents/skills/centraldark-operational-method/Skills/segredo-agente-remoto/SKILL.md).

Antes de cada alteração: localizar owner e checkpoint na pasta atual, pais, subpastas pertinentes e mapa canônico. Reutilizar o existente. Somente criar um checkpoint quando a ausência for comprovada, fora de escopo já governado. Não criar outro checkpoint ativo neste fork ou no Core.

**Todo commit da missão deve estar associado a um recibo com os 29 campos, na ordem abaixo**, no mesmo PR/RASTRO, e atualizar os critérios pertinentes no checkpoint canônico. O commit identifica MISSION_ID, DELTA_ID e o checkpoint; o recibo liga o SHA completo após publicação e readback, sem auto-referência impossível. Não declarar PASS sem prova. Campo desconhecido = PENDENTE/UNKNOWN com motivo; campo inaplicável = NAO_APLICAVEL com justificativa. Não registrar segredos, sessões ou credenciais.

```yaml
MISSION_ID:
CHECKPOINT_ID:
DELTA_ID:
FINDING_ID:
DATA_ISO:
AGENTE:
OWNER:
REPO:
BRANCH:
MAIN_SHA:
HEAD_SHA:
BLOB_SHA:
ARQUIVO:
LINHA:
DESCOBERTA:
HIPOTESE:
CAUSA:
BASELINE_T0:
MENOR_DELTA:
TESTE:
RESULTADO_T1:
CONTRAPROVA:
EVIDENCIA_SHA256:
RECIBO:
STATUS:
DEPENDENCIAS:
ULTIMO_PASS:
NEXT_CURSOR:
FIXED_POINT:
```

## Missão do fork — atualização da referência 0.3.6

- Fonte original: [revisão informada pelo NPM](https://github.com/wonderwhy-er/DesktopCommanderMCP/tree/7dc1199ca663159fe57770a0b8b3ca78b715c908); pacote @wonderwhy-er/desktop-commander@0.3.6.
- Baseline do fork: [v0.3.3](https://github.com/ServerVpss/CentralDark-DesktopCommanderMCP-main/commit/bce370e9395f5bc74eda34913e5ae1dee48df8f8).
- Owner integrado: [CentralDark-DesktopCommanderMCP](https://github.com/ServerVpss/CentralDark/tree/main/CentralDark-Core/apps/modulos/mcp/CentralDark-DesktopCommanderMCP).
- Roadmap/checklist: consultar e atualizar o checkpoint canônico, preservando os critérios e o último verde. Nesta frente: importar somente novidades aplicáveis, reconciliar código e dependências, preservar ferramentas próprias, gerar dist, conectar o motor remoto persistente ao Gateway e Supabase próprios, validar comandos Windows/Linux e empacotamento para o Agente Remoto existente, testar o dispositivo autorizado real e publicar as revisões correspondentes. Não copiar sessões, destinos do fornecedor, telemetria ou node_modules entre sistemas. Não criar outro motor/serviço.
- O agente que já trabalha no candidato da VPS permanece escritor do código; este delta é documental. Não reiniciar a suite nem promover código sem seus resultados. Build, autorização, presença online, ferramentas e publicação são provas distintas.
- A exigência acima é normativa; a existência de um gate automatizado que valide os recibos ainda deve ser verificada no owner existente. Não simular sua execução.

## Recibo inicial — pré-publicação
```yaml
MISSION_ID: MCP-REMOTE-PARITY-20261218
CHECKPOINT_ID: MCP-CANONICO
DELTA_ID: MCCC-FORK-ENTRY-01
FINDING_ID: FORK-CHECKPOINT-ABSENT
DATA_ISO: 2026-12-18T14:54:53-03:00
AGENTE: ChatGPT / coordenacao
OWNER: DesktopCommanderMCP fork; MCP Core como owner do estado
REPO: ServerVpss/CentralDark-DesktopCommanderMCP-main
BRANCH: feat/centraldark-mcp-remote-parity
MAIN_SHA: bce370e9395f5bc74eda34913e5ae1dee48df8f8
HEAD_SHA: bce370e9395f5bc74eda34913e5ae1dee48df8f8
BLOB_SHA: 48fa780f2b43814da668ef4b1428ac41e792d6ab
ARQUIVO: package.json
LINHA: PENDENTE: linha do manifesto nao medida
DESCOBERTA: Fork proprio v0.3.3; arvore de 746 entradas sem checkpoint local
HIPOTESE: Vincular a continuidade ao checkpoint MCP existente
CAUSA: Ausencia de entrada local comprovada na arvore do fork
BASELINE_T0: MAIN do fork v0.3.3; Core com checkpoint mcp.md
MENOR_DELTA: Criar apenas entrada local e contrato de registro
TESTE: Leitura GitHub de repositorio, ref, arvore e package.json
RESULTADO_T1: Fork confirmado; PR e readback do commit pendentes
CONTRAPROVA: Nao declarar build, runtime, publicacao ou gate automatico aprovados
EVIDENCIA_SHA256: PENDENTE: SHA-256 nao calculado nesta leitura; blob Git informado
RECIBO: https://github.com/ServerVpss/CentralDark-DesktopCommanderMCP-main/blob/bce370e9395f5bc74eda34913e5ae1dee48df8f8/package.json
STATUS: PENDENTE
DEPENDENCIAS: Checkpoint MCP Core e PR #2236; candidato do executor
ULTIMO_PASS: Repositorio e manifesto localizados
NEXT_CURSOR: Abrir PR equivalente; reconciliar delta do executor; testar no owner
FIXED_POINT: PENDENTE
```

Após o commit, registrar seu SHA real e o blob deste arquivo no mesmo PR, sem reescrever o histórico.
