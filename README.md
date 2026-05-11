# Análise de Eficácia de Testes com Teste de Mutação

**Utilizando StrykerJS**

---

## 1. Introdução

A cobertura de código é amplamente utilizada como métrica de qualidade de testes. Entretanto, uma alta cobertura não garante que os testes sejam eficazes na detecção de defeitos — ela mede apenas quais linhas foram executadas, não se o comportamento foi verificado corretamente.

O teste de mutação aborda essa limitação introduzindo pequenas alterações sintáticas (mutações) no código-fonte e verificando se a suíte de testes é capaz de detectá-las. Se um teste falha com o código mutado, o mutante é considerado "morto". Caso contrário, o mutante "sobrevive", indicando uma fraqueza na suíte de testes.

Neste trabalho, utilizou-se a ferramenta StrykerJS para avaliar e aprimorar a suíte de testes de uma biblioteca de 50 operações matemáticas em JavaScript, demonstrando na prática a diferença entre cobertura de código e eficácia de testes.

---

## 2. Análise Inicial

### 2.1 Cobertura de Código

A execução inicial da suíte de testes (50 testes com Jest) revelou:

| Métrica | Valor |
|---------|-------|
| Cobertura de Statements | 85,41% |
| Cobertura de Branches | 58,82% |
| Cobertura de Functions | 100% |
| Cobertura de Lines | 98,64% |

### 2.2 Mutation Score Inicial

A primeira execução do StrykerJS gerou **213 mutantes** e revelou um mutation score de apenas **73,71%**, com 44 mutantes sobreviventes e 12 sem cobertura alguma.

### 2.3 Discrepância entre Métricas

![Cobertura vs Mutation Score](imagens/fig1_cobertura_vs_mutacao.png)
*Figura 1: Comparação entre cobertura de código e mutation score.*

A discrepância é evidente: enquanto a cobertura de linhas sugere uma suíte quase perfeita (98,64%), o mutation score revela que 26,29% dos defeitos simulados não seriam detectados. Isso ocorre porque os testes originais verificavam apenas o "caminho feliz" — por exemplo, testavam que `isPar(100)` retorna `true`, mas nunca verificavam que `isPar(7)` retorna `false`.

---

## 3. Análise de Mutantes Críticos

### 3.1 Mutante: isPrimo — Remoção do Loop

O Stryker substituiu o corpo do loop de verificação de primalidade por um bloco vazio:

```javascript
// Original
for (let i = 2; i < n; i++) {
  if (n % i === 0) return false;
}
// Mutante (Survived)
for (let i = 2; i < n; i++) {}
```

**Por que sobreviveu:** O teste original verificava apenas que `isPrimo(7)` retorna `true`. Com o loop vazio, a função sempre retorna `true` para qualquer n > 1, e o teste não detectava isso pois nunca testava um número composto.

**Solução:**
```javascript
expect(isPrimo(4)).toBe(false);
expect(isPrimo(1)).toBe(false);
expect(isPrimo(0)).toBe(false);
expect(isPrimo(2)).toBe(true);
```

### 3.2 Mutante: celsiusParaFahrenheit — Troca de / por *

```javascript
// Original
return (celsius * 9/5) + 32;
// Mutante (Survived)
return (celsius * 9 * 5) + 32;
```

**Por que sobreviveu:** O único teste usava `celsius = 0`, onde `(0 * 9/5) + 32 = 32` e `(0 * 9 * 5) + 32 = 32` produzem o mesmo resultado. Qualquer multiplicação por zero anula a diferença entre os operadores.

**Solução:**
```javascript
expect(celsiusParaFahrenheit(100)).toBe(212);
```

### 3.3 Mutante: isMaiorQue — Substituição por true

```javascript
// Original
function isMaiorQue(a, b) { return a > b; }
// Mutante (Survived)
function isMaiorQue(a, b) { return true; }
```

**Por que sobreviveu:** O teste usava apenas `isMaiorQue(10, 5)`, que retorna `true` tanto no código original quanto no mutante. Sem um caso onde o resultado esperado é `false`, o mutante passa despercebido.

**Solução:**
```javascript
expect(isMaiorQue(5, 10)).toBe(false);
expect(isMaiorQue(5, 5)).toBe(false);
```

---

## 4. Resultados Finais

![Evolução do Mutation Score](imagens/fig3_evolucao.png)
*Figura 2: Evolução do mutation score após aprimoramento.*

| Métrica | Antes | Depois |
|---------|-------|--------|
| Mutation Score | 73,71% | **96,71%** |
| Mutantes Mortos | 154 | 203 |
| Mutantes Sobreviventes | 44 | 7 |
| Sem Cobertura | 12 | 0 |

![Distribuição dos Mutantes](imagens/fig2_distribuicao_mutantes.png)
*Figura 3: Distribuição dos mutantes antes e depois do aprimoramento.*

### 4.1 Mutantes Equivalentes

Os 7 mutantes restantes foram classificados como **equivalentes** — produzem comportamento idêntico ao código original para qualquer entrada possível:

- **Fatorial (4 mutantes):** A condição `if (n === 0 || n === 1) return 1` é redundante com o loop `for(i=2; i<=n)`, que naturalmente não executa para n ≤ 1.
- **produtoArray (1 mutante):** O `reduce` com valor inicial 1 em array vazio já retorna 1 sem necessidade do `if`.
- **clamp (2 mutantes):** Trocar `<` por `<=` não altera o resultado quando `valor === min`, pois o retorno seria `min` em ambos os casos.

O problema dos mutantes equivalentes é uma limitação conhecida e teoricamente indecidível do teste de mutação.

---

## 5. Conclusão

Este trabalho demonstrou na prática que a cobertura de código, embora útil, é uma métrica insuficiente para avaliar a qualidade de uma suíte de testes. Uma cobertura de 98,64% coexistia com um mutation score de apenas 73,71%, revelando que os testes executavam o código sem efetivamente verificar seu comportamento.

O teste de mutação mostrou-se uma ferramenta poderosa para identificar fraquezas específicas nos testes, guiando a escrita de asserções mais eficazes. A análise dos mutantes sobreviventes revelou padrões recorrentes de fragilidade: testes que verificam apenas o caso positivo, uso de valores triviais (como zero) que mascaram erros aritméticos, e ausência de testes para condições de contorno.

Após o aprimoramento direcionado, alcançou-se um mutation score de 96,71%, com os mutantes restantes sendo equivalentes — demonstrando que o limite teórico foi atingido para este código.

---

## 6. Referências

- [1] Stryker Mutator. "StrykerJS Documentation", 2024. Disponível em: https://stryker-mutator.io/docs/
- [2] Stryker Mutator. "Supported Mutators", 2024. Disponível em: https://stryker-mutator.io/docs/mutation-testing-elements/supported-mutators/

---

## Estrutura do Projeto

```
operacoes-mutante/
├── src/
│   └── operacoes.js          # 50 funções matemáticas
├── test/
│   └── operacoes.test.js     # Suíte de testes aprimorada
├── imagens/
│   ├── fig1_cobertura_vs_mutacao.png
│   ├── fig2_distribuicao_mutantes.png
│   └── fig3_evolucao.png
├── relatorio/
│   └── relatorio_mutacao.pdf
├── gerar_relatorio.py        # Script para gerar o PDF
├── stryker.config.json       # Configuração do StrykerJS
└── package.json
```

## Como Executar

```bash
# Instalar dependências
npm install

# Rodar testes
npm test

# Rodar testes com cobertura
npm test -- --coverage

# Executar análise de mutação
npx stryker run

# Gerar relatório PDF (requer Python 3)
python3 -m venv .venv
.venv/bin/pip install --index-url https://pypi.org/simple/ matplotlib seaborn fpdf2
.venv/bin/python3 gerar_relatorio.py
```
