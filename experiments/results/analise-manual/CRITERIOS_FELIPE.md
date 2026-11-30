# Critérios para a Análise Manual — Felipe

Este documento define a estrutura de colunas e os critérios de julgamento para a análise manual das ocorrências detectadas pela análise dinâmica (Jalangi2) nos merges do lote.

> **Terminologia:** Evita-se chamar o alerta gerado pela ferramenta de "conflito", pois a ferramenta detecta **ocorrências de fluxo** (`OA`, `DF` ou `CF`), e não necessariamente um conflito semântico. O termo **conflito** fica reservado apenas para **Possíveis conflitos semânticos** após a verificação de interferência.

---

## 1. Estrutura sugerida das colunas

Além das colunas de identificação automática já geradas pela planilha (`Caso`, `Grupo`, `Projeto`, `Arquivo`, `Pasta`, `Linha 1`, `Código da linha 1`, `Linha 2`, `Código da linha 2`, `Base (CF)`, `Estado`, `Pilha de chamadas`, etc.), as colunas da análise manual passam a ser estruturadas assim:

| Coluna | Valores esperados | O que preencher |
|---|---|---|
| **Ocorrência detectada** | Texto curto / ID (ex.: `#2 de 2` — leitura/escrita em `ret.KEY_MODS`) | Qual ocorrência/alerta foi sorteado e analisado no caso (sem usar o termo "conflito"). |
| **Tipo de fluxo detectado e justificativa** | `OA`, `DF` ou `CF` + justificativa | Qual dos 3 fluxos ocorreu (`OA`, `DF` ou `CF`), indicando se o fluxo realmente existe no código executado e por quê (quem escreve, quem lê/sobrescreve ou onde confluem). |
| **Teve interferência?** | `Sim` / `Não` | Se houve alteração incompatível/diferente entre versões segundo os 3 modelos de interferência abaixo (respeitando as regras de arrays, objetos e refatorações). |
| **Tipo de interferência** | `Triângulo superior`, `Triângulo lateral`, `Losango`, combinação deles, ou `N/A` | Qual(is) dos 3 tipos de interferência foi(ram) observado(s) entre `base`, `left`, `right` e `merge`, com a comparação dos valores. |
| **Possíveis conflitos semânticos** | `Sim` / `Não` / `Inconclusivo` + justificativa | Se a interferência observada pode representar uma alteração indesejada do comportamento esperado. Usa-se *"possíveis"* porque não conhecemos a intenção exata dos programadores ao fazer as mudanças. |
| **Evidência / Observações** | Trechos de diff/código e notas | Trechos relevantes de `base.js`, `left.js`, `right.js`, `merge.js`, `diff_left.diff` e `diff_right.diff` que sustentam a classificação, mais nível de confiança (`Alta`, `Média`, `Baixa`). |

---

## 2. Tipos de fluxo detectado

1. **OA (*Overriding Assignment*):** ambos os lados (`L` e `R`) escrevem na mesma variável, elemento de array (mesmo índice) ou propriedade de objeto (mesma chave), e uma escrita sobrescreve a outra na execução do merge.
2. **DF (*Data Flow*):** um lado (`L` ou `R`) define/escreve um valor em uma variável, índice de array ou propriedade de objeto, e o outro lado (`R` ou `L`) lê/consome esse valor durante a execução do merge.
3. **CF (*Confluence Flow*):** um dado influenciado por `L` e um dado influenciado por `R` alcançam um ponto comum (por exemplo, uma mesma expressão, atribuição ou chamada na versão `base`/comum).

> Na coluna **Tipo de fluxo detectado e justificativa**, registre o tipo (`OA`, `DF` ou `CF`) e explique concretamente qual estado/variável/propriedade participa do fluxo e se o fluxo de fato acontece no código.

---

## 3. Os 3 tipos de interferência

A interferência é avaliada comparando o valor de uma mesma **variável, elemento, índice de array ou propriedade de objeto** nas quatro versões do código: **`base`**, **`left`**, **`right`** e **`merge`**.

### 3.1 Triângulo superior
Acontece quando o valor em `base`, `left` e `right` são **todos diferentes entre si**:
- `valor(base) ≠ valor(left)`
- `valor(left) ≠ valor(right)`
- `valor(base) ≠ valor(right)`

Ou seja, cada versão (`base`, `left` e `right`) apresenta um valor distinto para aquele mesmo elemento/variável/propriedade/índice.

### 3.2 Triângulo lateral
Acontece quando há três valores distintos envolvendo `base`, **um dos lados** (`left` **ou** `right`) e `merge`:
- **Lado Left:** `valor(base)`, `valor(left)` e `valor(merge)` são todos diferentes entre si (`base ≠ left`, `left ≠ merge`, `base ≠ merge`); **ou**
- **Lado Right:** `valor(base)`, `valor(right)` e `valor(merge)` são todos diferentes entre si (`base ≠ right`, `right ≠ merge`, `base ≠ merge`).

### 3.3 Losango
Acontece quando `base`, `left` e `right` mantêm o **mesmo valor**, mas `merge` produz um valor **diferente**:
- `valor(base) == valor(left) == valor(right)`
- `valor(merge) ≠ valor(base)`

### Resumo comparativo

| Tipo de interferência | Relação entre `base`, `left`, `right` e `merge` |
|---|---|
| **Triângulo superior** | `base`, `left` e `right` têm valores todos diferentes entre si |
| **Triângulo lateral** | (`base`, `left`, `merge` todos diferentes) **ou** (`base`, `right`, `merge` todos diferentes) |
| **Losango** | `base == left == right` e `merge ≠ base` |

---

## 4. Regras de granularidade e refatoração

Ao verificar se houve interferência (e ao avaliar os fluxos `OA`, `DF` e `CF`):

1. **Arrays (por índice):**
   - Alterações em **índices diferentes** de um mesmo array **não** configuram interferência (nem conflito nesse nível).
   - Só há interferência se ambos os lados afetarem o **mesmo índice** (ou o mesmo elemento) segundo os critérios da Seção 3.

2. **Objetos (por propriedade/atributo):**
   - Alterações em **propriedades/atributos diferentes** de um mesmo objeto **não** configuram interferência.
   - Só há interferência se as alterações atingirem a **mesma propriedade/atributo**.

3. **Refatorações contam como alterações:**
   - Mesmo que uma mudança seja uma refatoração (ex.: mover código para dentro de um objeto, renomear/reestruturar bloco, alterar indentação com exclusão e reinclusão no diff), **ela ainda é considerada uma alteração**, pois o `diff` registra remoção e inclusão daquelas linhas.

---

## 5. Possíveis conflitos semânticos

- Um **conflito semântico** ocorre quando há uma **interferência indesejada** — isto é, a combinação das mudanças de `left` e `right` no `merge` produz um comportamento que quebra ou contraria o que pelo menos um dos lados pretendia.
- Como não temos acesso direto à intenção dos desenvolvedores ao realizar cada commit, esta coluna deve ser tratada como **Possíveis conflitos semânticos** (`Sim`, `Não` ou `Inconclusivo`, com justificativa):
  - **`Sim`:** há interferência (pelos critérios da Seção 3) e indício claro de que o comportamento combinado no `merge` pode ser indesejado ou quebrar a semântica esperada por `left` ou `right`.
  - **`Não`:** não houve interferência, ou a interferência observada parece intencional/compatível/complementar entre os dois lados.
  - **`Inconclusivo`:** há interferência, mas sem contexto suficiente dos testes ou da regra de negócio para julgar se o comportamento no `merge` seria indesejado.

