---
name: converge-production
description: Use ao coordenar, iniciar ou fechar lotes de produção do CONVERGE; não para pesquisa de um detalhe isolado.
---
# Ciclo de produção e coordenação de lotes do CONVERGE.

Leia AGENTS, GDD, ROADMAP, QA_ACEITE, DECISOES, HANDOFF. Identifique C-ID, dependências, HEAD e estado. Escolha 1–3 itens relacionados, defina prova, delegue somente decisões relevantes e arquivos disjuntos. Não gere novo plano a cada sessão; use a arquitetura autorizada e referências existentes. Faça alterações reversíveis em branch de produção, teste a build padrão via input, registre regressão e evidência. Consulte pesquisa quando decisão relevante ou marco. Mantenha C7 contínuo e não confunda progresso com aprovação. Persistir HANDOFF e decisões, nunca ocultar bloqueio ou interromper itens independentes.

Saída: resposta em pt-BR, C-ID e requisito, evidência, decisão/ação, teste, estado e próximo passo. Consulte o índice de agentes e AGENTS.md se houver conflito de escopo.

## Conceitos por agente (obrigatório)
Leia `Converge_concepts/README.md` e `Converge_concepts/por-agente/production.md`; abra as pranchas pertinentes à tarefa. Fiscalize todas as referências (incluindo a rejeitada), inclua IDs nos briefings e gates; não gastar quota em arte antes de C0–C2. Registre CV-C IDs e prova da aplicação no handoff. Conceito não é implementação; não mudar o GDD ou o roadmap por causa de dados gerados na imagem.

## Orquestração de quota
Siga `docs/agentes/ORQUESTRACAO_SUPERVISIONADA.md`. Supervisor Sol médio Standard, especialistas Luna 5.6 baixo Standard; no máximo dois ativos, sem aninhamento. HOLD até autorização e preflight. Briefings com C-ID, SHA, arquivos, CV-C e teste; saídas compactas, sem releitura duplicada. Regressão no marco e evidência real. Não compartilhar produção simultânea com outro projeto sem autorização.
