## Gerador de Tabela Verdade para Lógica Proposicional (Java - Console)

Este projeto em Java implementa um sistema capaz de gerar e exibir a Tabela Verdade para fórmulas de Lógica Proposicional com uma, duas ou três variáveis (literais: $p, q, r$). O sistema é estruturado em duas classes principais: `Main` (interface de entrada) e `TabelaVerdade` (lógica de cálculo e exibição).

### ⚙️ Lógica do Sistema

O sistema suporta apenas um subconjunto específico de fórmulas proposicionais, definidas estritamente pela sua **estrutura de *string* (comprimento e ordem)**.

#### Variáveis e Operadores Suportados
* **Literais:** $p, q, r$
* **Operadores:**
    * **Conjunção ($\land$):** Representada por `^` (ou `ˆ` em certas partes do código)
    * **Disjunção ($\lor$):** Representada por `v`
    * **Negação ($\neg$):** Representada por `~`

### 1. Classe `TabelaVerdade.java`

Esta classe contém toda a lógica para validar a estrutura da fórmula e calcular os valores de verdade para diferentes combinações de literais.

#### Métodos de Implementação da Tabela:
* `printBit(boolean p)`: Retorna `'V'` (Verdadeiro) ou `'F'` (Falso) para formatar a saída.
* `tabelaUmLiteral(String formulaCorreta)`: Lida com fórmulas contendo apenas $p$ (e possivelmente $\neg p$).
* `tabelaDoisLiterais(String formulaCorreta)`: Lida com fórmulas de dois literais ($p, q$) e um operador binário, incluindo negações simples.
    * **Limitação:** A lógica de cálculo para 2 literais é incompleta e só lida com casos de 3 ou 4 caracteres (`p^q`, `~p^q`, `p^~q`), mas não o caso de dupla negação (`~p^~q`) ou as fórmulas de 5 caracteres testadas no `Main.java`.
* `tabelaTresLiterais(String formulaCorreta)`: Lida com fórmulas de três literais ($p, q, r$) e dois operadores binários.
    * **Lógica Detalhada:** A implementação é feita através de longos `if/else if` que verificam o **comprimento exato da *string* da fórmula** (5, 6, 7 ou 8) e a **posição dos operadores** e negações (`~`) para determinar a expressão booleana a ser calculada.

#### Métodos de Verificação de Estrutura (`achaFormula...`):
Os métodos `achaFormulaCom1Variavel`, `achaFormulaCom2Variaveis` e `achaFormulaCom3Variaveis` verificam se a *string* de entrada corresponde a um dos padrões de comprimento e ordem de caracteres pré-definidos. Se o padrão for reconhecido, a tabela correspondente é gerada.

### 2. Classe `Main.java`

A classe `Main` é o ponto de entrada e a interface com o usuário.

* Solicita ao usuário que insira a fórmula como uma *string* no console.
* Converte a entrada para minúsculas (`toLowerCase()`).
* Utiliza um `switch` baseado no **comprimento da *string* de entrada** para chamar o método de verificação de fórmula apropriado na classe `TabelaVerdade`.

#### Fórmulas de Teste por Comprimento (Implementadas no `Main.java`)

| Comprimento (`length()`) | Literais | Exemplo de Teste (Estrutura) |
| :---: | :---: | :--- |
| **1 ou 2** | 1 | `p`, `~p` |
| **3 ou 4** | 2 | `p^q`, `~p^q` |
| **5** | 2 ou 3 | `~p^~q` (2 literais, negação dupla) ou `p^q^r` (3 literais, sem negação) |
| **6, 7 ou 8** | 3 | Fórmulas complexas de 3 literais com diferentes combinações de negações e operadores |

### Limitações Notáveis

1.  **Flexibilidade de Sintaxe Zero:** O *parser* não usa técnicas de análise sintática (como árvores ou recursão) e só funciona para as **poucas combinações exatas de caracteres** e comprimentos que foram codificadas nos `if/else`.
2.  **Operadores Fixos:** Apenas a Conjunção, Disjunção e Negação são implementadas nos cálculos de 3 literais. Implicação ($\to$) e Bimplicação ($\leftrightarrow$) não são suportadas.
3.  **Ambiguidade na Prioridade:** O cálculo das fórmulas de 3 literais é resolvido diretamente por uma única expressão booleana. Embora isso funcione para a estrutura fixa, não permite a inserção de parênteses para mudar a ordem de avaliação (ex: $p \land (q \lor r)$ vs $(p \land q) \lor r$).
