# Resultados

| Arquivo | O que é |
|---|---|
| [`resultados.xlsx`](resultados.xlsx) | **Todos os resultados numa planilha**: funil, lote, conflitos, cruzamento com o Newminerjs, suítes (Amanda, Italo nas 4 traduções, toys) e a análise manual (aba *Análise manual*). A aba *Leia-me* explica cada aba. |
| [`analise-manual/`](analise-manual/) | Os 29 casos com conflito do lote, uma pasta por caso; a análise manual (`analise_manual.xlsx`, com cópia em `.csv`) e os critérios (`CRITERIOS_FELIPE.md`). |
| `dados/suites.json` | Resultados das suítes, usados pela planilha. |
| `dados/estudo_traducao_italo.xlsx` | Estudo de tradução do Italo (custo em tokens, resultado por amostra, execuções e achados), colado na aba *Traduções (Italo)*. |

## Regenerar

A planilha é gerada, não editada à mão. O que é mantido à mão fica em arquivos próprios, que o gerador copia para a planilha: a análise manual (`analise-manual/analise_manual.xlsx`) e o estudo de tradução do Italo (`dados/estudo_traducao_italo.xlsx`). Edite esses arquivos, não o `resultados.xlsx`.

```bash
node experiments/results/coletar_suites.js     # roda as suítes (OA, DF/CF, traduções, toys) → dados/suites.json
node experiments/results/gerar_casos.js        # lote → analise-manual/ (pastas dos casos, casos.json, README)
python3 experiments/results/gerar_planilha.py  # tudo → resultados.xlsx  (requer: pip install openpyxl)
```

O lote usado no trabalho está publicado em `dados/lote/` (veja [`dados/README.md`](../../dados/README.md)); `make reproduzir-rapido` regenera as suítes e a planilha a partir dele, e `make casos` regenera as pastas dos casos (precisa dos clones dos projetos). O cruzamento com o Newminerjs (`tabela_mesma_funcao.csv`) vem de `experiments/wild/cross-newminerjs.js`.

Sem o `analise_manual.xlsx`, o gerador cria a aba *Conflitos sorteados*, vazia (um registro sorteado por amostra, semente 20261123), como modelo para refazer a análise.

A primeira rodada da análise manual (por amostra, com três revisores) foi deixada de lado; as respostas preenchidas estão em [`analise-manual/historico/`](analise-manual/historico/).
