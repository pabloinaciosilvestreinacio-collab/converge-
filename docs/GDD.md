# GDD — CONVERGE (v0.1)
## Identidade aprovada
FPS tático competitivo de rodadas, independente de Dead Case. Não battle royale, nem shooter militar fotorealista. Proposta central: escolha livre de kits tecnológicos virtuais antes de rodadas, com mesma base de controles, e múltiplos objetivos que criam decisões durante a rodada. Vencer depende de jogo em equipe, leitura de risco, precisão de gameplay e troca de informação. Identidade adulta, cartunesca e original. Nome de trabalho CONVERGE; marca não verificada.

## Modos e fases
- **Circuito** (primeiro): arena compacta com terminais A/B/C. O protótipo deve permitir ativar dois terminais em sequência, indicar o primeiro objetivo disputado e contestar o progresso. Regras exatas de vitória, troca de lado, tempo e empate serão testadas; não consolidar uma regra antes de provar que as duas equipes podem reagir.
- **2v2**: duelo compacto para 4 jogadores; pode testar Circuito reduzido e minidesafios sem dividir matchmaking.
- **3v3**: primeira escala completa de Circuito, 6 jogadores.
- **5v5**: expansão após testes de 3v3. Modo clássico de objetivo fictício de bomba/desarme no backlog, não prioridade inicial.
- Treino solo/bots e lobby de teste; não prometer bots, ranked ou servidores públicos antes da implementação.

## Loop de rodada (hipótese de teste)
Escolher aparência + kit -> planejar objetivo -> disputar o primeiro terminal -> reagir à rota revelada -> segundo objetivo ou conclusão da rodada -> feedback breve -> trocar kit/planejar nova tentativa. Objetivos, rodadas e papéis devem ter leitura instantânea. Meta inicial de partida 10–15 min a validar; uma vida por rodada é hipótese de partida, não compromisso definitivo.

## Kits modulares por lado (D10)
Dois slots por jogador. Orçamento experimental 5 pontos, ECO 2 / ÂNCORA 3 / PRISMA 2 / FLUXO 2 (valores de mockup, não balanceamento definitivo).
| Módulo | Função no jogo | Contrajogo a validar |
| --- | --- | --- |
| ECO | Informa atividade recente em terminais (não identifica oponentes através de paredes). | Informação expira; comportamento de terminal claro. |
| ÂNCORA | Estabiliza temporariamente captura de objetivo. | Duração curta e contestação legítima. |
| PRISMA | Tela visual abstrata temporária. | Sinalização e duração visíveis. |
| FLUXO | Acelera brevemente interação com objetivo. | Custo de oportunidade e feedback. |
O jogador escolhe pela configuração e pelo lado, não pelo personagem. Sem poderes exclusivos, vantagem por skin ou vantagem paga. **D10 (30/12/2026):** ataques e defesas têm catálogos próprios, com troca automática de catálogo na troca de lado. A tabela acima registra a base V20; a distribuição por lado, quatro módulos novos propostos e regras de troca estão no [contrato D10](KITS_POR_LADO.md). A quantidade de rodadas e os efeitos específicos são hipóteses para testes. Permitir combinações válidas e explicar custos, duração e limites com UI clara. Variáveis ajustáveis por dados; registrar mudança e resultados.

## Critérios de diversão
O jogador consegue explicar objetivos sem manual, entende por que perdeu, identifica módulo ativo, aprende com a rodada, reconfigura kit por escolha e quer jogar de novo. Evitar complexidade artificial, espera prolongada, feedback obscuro e disparidades visuais. Medir em testes cegos gravados com consentimento; não inventar retenção.

## D08 — Arquitetura variável
Antes da rodada, equipes escolhem configurações que alteram conexões físicas (portas e passagens). As mudanças são perceptíveis, com estados discretos e rota alternativa; trava durante a rodada. Ver [contrato de projeto](ARQUITETURA_VARIAVEL.md). Escolha de equipes, empate e orçamento ainda são hipóteses. Não consolidar regras antes de playtest.
