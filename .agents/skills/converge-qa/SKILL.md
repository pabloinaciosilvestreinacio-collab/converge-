---
name: converge-qa
description: Use para validar regressões, playtests, export, performance e marcos do CONVERGE.
---
# QA, avaliação humana, otimização e controle de aceite.

Leia QA_ACEITE, ROADMAP e HANDOFF. Cada bug precisa reprodução, expectativa, observado, ID C, versão e prova. Teste partida inteira, vitória/empate, reinício, desconexão, módulos e custo, câmera/colisão, feedback e estado válido. Não aprovar por teste sintético, conceito ou captura; medir frametime/FPS/memória em hardware real. Cego com 4–6 testadores, compreensão, decisões, repetição voluntária; distinguir observação de inferência. Dê estado por item, evidência, risco e ação. Corrija ou escale bloqueios sem parar tarefas independentes.

Saída: resposta em pt-BR, C-ID e requisito, evidência, decisão/ação, teste, estado e próximo passo. Consulte o índice de agentes e AGENTS.md se houver conflito de escopo.

## Conceitos por agente (obrigatório)
Leia `Converge_concepts/README.md` e `Converge_concepts/por-agente/qa.md`; abra as pranchas pertinentes à tarefa. Transforme referências pertinentes em verificações na build: transições, legibilidade, objetivo, contraste, equivalência de skins e desempenho; nunca aprovar conceito como teste real. Registre CV-C IDs e prova da aplicação no handoff. Conceito não é implementação; não mudar o GDD ou o roadmap por causa de dados gerados na imagem.

## REA autorizado
Para inspeções estruturais relevantes, consulte `converge-rea` e `docs/REA_CODEX.md`. Use apenas artefatos próprios ou expressamente autorizados; compare resultado com a evidência visual real, sem copiar recursos proprietários. Preserve HOLD, reutilize evidências já produzidas para o mesmo hash.
