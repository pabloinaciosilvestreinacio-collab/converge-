# CONVERGE — equipe de produção econômica

**Estado: HOLD.** Fundação documental, sem produção autorizada. A organização de agentes não autoriza rodar código, consumir quota em tarefas novas, criar builds ou começar C0. Preservar o projeto independente e o acervo visual.

## Hierarquia e limites
- Supervisor único: GPT-6.2 Sol, raciocínio médio, Standard; decide o lote, verifica evidências e integra. Não delegar a outro supervisor, nem executar correções rotineiras no lugar do worker.
- Oito especialistas: GPT-5.6 Luna, raciocínio baixo, Standard. 1 ativo em tarefas sequenciais; no máximo 2 simultâneos, inclusive pesquisa/QA, somente com escopos disjuntos. Sem subdelegação e sem substituição automática por modelo mais caro.
- A quota Plus é compartilhada entre projetos. Não rodar CONVERGE paralelamente à produção de DEAD CASE sem liberação explícita de Pablo. Não comprar créditos nem contornar limites.
- Perfis e skills são persistentes, não processos em execução. Conversas visíveis no desktop são independentes dos workers runtime. Verificar modelo/effort/tier e capacidade real antes do primeiro lote autorizado; se não comprovável, HOLD e informar. Não repetir preflight sem mudança de configuração.

## Receitas por especialista
| Papel | Entrega | Próxima atuação |
|---|---|---|
| 01 Gameplay | Controles FPS, estados, câmera, interação | C0/C1: arena cinza, entrada real, reinício e colisão estável. |
| 02 Game design | Modo Circuito, kits, regras e equilíbrio | C2: objetivo legível, estados, 2v2/3v3, partidas completas. |
| 03 Multiplayer | Lobby privado, estado autoritativo e reconexão | C3 só após C2: dois clientes, depois seis; testes de jogo. |
| 04 Level design | Rotas, zonas e blockout original | C0 arena mínima; C4 mapa competitivo depois do loop. |
| 05 Arte/animações | Rig, personagens estilizados e braços 1P | C1 só provisórios necessários; C5 acabamento e transições. |
| 06 UX/áudio | HUD discreto, menu, feedback, acessibilidade | C2 sinais mínimos; C6 menus e áudio original sem copiar. |
| 07 QA/otimização | Regressão, playtest, export, medição | C7 contínuo, priorizar teste de entrada real e hardware. |
| 08 Pesquisa | Decisões de risco, referência e gate de aceite | Consultar fontes oficiais/licenças só nas dúvidas não resolvidas. |

## Briefing mínimo e economia
- `C-ID | SHA | objetivo | arquivos/símbolos autorizados | CV-C | reprodução | aceite | teste | não fazer`. Consultar AGENTS e documentos obrigatórios conforme função; reaproveitar leitura validada no mesmo contexto, não dispensar critérios. Apenas seções e imagens pertinentes. Não enviar GDD inteiro em cada delegação.
- Um escritor por arquivo. Devolver diff e comandos úteis com saída resumida, exit code, primeiro erro e caminho para logs brutos. Agrupar operações seguras, usar scripts determinísticos para regressão, não pedir ao modelo para reprocessar resultados extensos.
- Teste direcionado a cada alteração e regressão integrada no marco; duas tentativas sem avanço → escalar. Respostas de workers ≤80 palavras mais referências; supervisor ≤120, priorizar evidência jogável. Registrar checkpoint, teste, CV-C, pendência e próximo passo. Não transformar teste sintético em aceite.
- Medir quota antes/depois de marcos quando observável; relacionar custo com entregas realmente aprovadas, não número de commits. Se não houver medida, registrar desconhecido. Não prometer porcentagem de economia nem afirmar que a existência de vários chats reduz tokens.

## Fila
C0 → C1 → C2, C7 contínuo; depois C3–C6 conforme ROADMAP. Sem arte massiva, loja/ranking, 5v5 ou modo clássico antes do gate. Preservar todos os requisitos.

Fontes: [limites compartilhados](https://help.openai.com/pt-br/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits), [subagentes e custos](https://developers.openai.com/api/docs/guides/responses-multi-agent), [skills e contexto](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra).
