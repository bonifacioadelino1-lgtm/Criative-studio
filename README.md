# Creative Studio — atualizações

Este repositório só guarda as atualizações das apps (sem código). As apps leem `update.json`.

Versão atual: **8.3.11** (2026-12-04)

- Pré-visualização com dois vídeos ao mesmo tempo (Reagir, sobreposições) sem colar: quando um vídeo se atrasa ou adianta um pouco, recupera aceleran…
- Reagir: vídeos pesados (1080p ou mais) usam automaticamente a cópia leve na pré-visualização; a exportação lê sempre os originais.
- As miniaturas da linha do tempo já não são geradas enquanto o vídeo toca, para não disputarem o descodificador.
- Som: o limitador final passa a controlar também os picos entre amostras (true peak), por isso o ficheiro exportado não satura depois da codificação…
- Reagir: corrigida a gravação alternativa (aparelhos sem WebCodecs).
