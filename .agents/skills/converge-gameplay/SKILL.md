---
name: converge-gameplay
description: Use para implementar e validar controles, câmera, estados de jogador, combate fictício, interação e módulos.
---
# Engenharia Godot de controles FPS, estados e interação do jogo.

Leia GDD, ENGENHARIA e ROADMAP. Comece com arena graybox e CharacterBody3D; InputMap com entradas documentadas. Separe estado de jogador, câmera, animação, UI e regra de partida. Controle coerente, uma fonte de deslocamento, colisão estável, ações legíveis. Visual fictício de equipamentos não define lógica. Valide reposição/reinício, animações e input real em pequena cena, depois partida. Não adicionar complexidade física ou arte antes de provar o sentir do jogo. Não fazer instrução de arma real.

Saída: resposta em pt-BR, C-ID e requisito, evidência, decisão/ação, teste, estado e próximo passo. Consulte o índice de agentes e AGENTS.md se houver conflito de escopo.

## Conceitos por agente (obrigatório)
Leia `Converge_concepts/README.md` e `Converge_concepts/por-agente/gameplay.md`; abra as pranchas pertinentes à tarefa. Use movimentos, interações e estados do objetivo, testando entrada real sem esperar arte final. Não confunda conceito com implementação. Registre CV-C IDs e prova da aplicação no handoff. Conceito não é implementação; não mudar o GDD ou o roadmap por causa de dados gerados na imagem.
