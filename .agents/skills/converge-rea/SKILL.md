---
name: converge-rea
description: Use REA oficial para inspecionar metadados de arquivos 3D, pacotes e artefatos próprios ou autorizados; especialmente em revisão de assets, animação e QA do CONVERGE. Não use a cada microtarefa.
---

# REA no CONVERGE
Leia somente esta skill, `docs/REA_CODEX.md` e a seção pertinente de `docs/REA_ANIMACAO_FPS.md`.

1. Confira a origem, a licença e a autorização de cada arquivo. Analise apenas artefatos próprios ou expressamente liberados para isso. Para jogos comerciais, referências audiovisuais públicas e documentação oficial, sem extração do cliente, binários, memória, rede, anticheat ou assets proprietários.
2. Se o MCP oficial REA já estiver disponível, use a ferramenta `inspect_artifact` com caminho absoluto e `detail: "summary"` se anunciado. Consulte `inspect_analysis_view` para uma dúvida concreta, não para ler tudo novamente.
3. Se MCP não existir, use o CLI oficial `rea-agents@7.1.0` em diretório de trabalho confiável fora do alvo, conforme `docs/REA_CODEX.md`. Confirme versão e execute uma inspeção pequena em um arquivo autorizado. Se o ambiente bloquear a instalação/rede, registre o bloqueio sem contornar restrições.
4. Registre somente origem/licença, hash do artefato, identificação da evidência, resultado, limitações e decisão de aceite. Mantenha evidência completa no laboratório local, não publique arquivos privados.
5. Em modelos 3D, REA prova propriedades estruturais do contêiner, não qualidade de geometria, poses ou animações. Revise visualmente no Blender/Godot; V16 foi rejeitado por clipping. Não promova a produção sem aprovação artística e QA.
6. Sem servidor persistente extra quando só precisar de CLI; não instale provedores de análise binária. Consulte supervisor se houver bloqueio. O HOLD continua.

Saída curta: arquivo e licença; resultado REA; evidência visual; pendência; decisão. Não duplicar inspeções que já tenham a mesma identidade de arquivo.
