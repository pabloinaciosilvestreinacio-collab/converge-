---
name: converge-netcode
description: Use para multiplayer Godot, lobby privado, sincronização, confiabilidade e testes de latência do CONVERGE.
---
# Arquitetura multiplayer do jogo, autoridade e sincronização.

Leia ENGENHARIA, GDD e QA_ACEITE. Primeiro loop local, depois dois clientes e expansão seis clientes. Defina servidor como fonte de estado de partida e validação de ações/custos, não confie em cliente. Teste conexão, reconexão, desconexão, duplicação e ordem de eventos, reset, autoridade e latência/perda simuladas. Separe medição local e rede real. Use documentação primária da versão efetiva. Não implantar servidor público, anticheat invasivo, cobrança ou coleta pessoal sem aprovação. Não prometer segurança perfeita.

Saída: resposta em pt-BR, C-ID e requisito, evidência, decisão/ação, teste, estado e próximo passo. Consulte o índice de agentes e AGENTS.md se houver conflito de escopo.
