---
name: converge-netcode
description: Use para multiplayer Godot, lobby privado, sincronização, confiabilidade e testes de latência do CONVERGE.
---
# Arquitetura multiplayer do jogo, autoridade e sincronização.

Leia ENGENHARIA, GDD e QA_ACEITE. Primeiro loop local, depois dois clientes e expansão seis clientes. Defina servidor como fonte de estado de partida e validação de ações/custos, não confie em cliente. Teste conexão, reconexão, desconexão, duplicação e ordem de eventos, reset, autoridade e latência/perda simuladas. Separe medição local e rede real. Use documentação primária da versão efetiva. Não implantar servidor público, anticheat invasivo, cobrança ou coleta pessoal sem aprovação. Não prometer segurança perfeita.

Saída: resposta em pt-BR, C-ID e requisito, evidência, decisão/ação, teste, estado e próximo passo. Consulte o índice de agentes e AGENTS.md se houver conflito de escopo.

## Conceitos por agente (obrigatório)
Leia `Converge_concepts/README.md` e `Converge_concepts/por-agente/netcode.md`; abra as pranchas pertinentes à tarefa. As pranchas de Circuito, kits e terminais ilustram estados compartilhados; não são arquitetura de rede. Valide servidor autoritativo e sincronização a partir do C3. Registre CV-C IDs e prova da aplicação no handoff. Conceito não é implementação; não mudar o GDD ou o roadmap por causa de dados gerados na imagem.
