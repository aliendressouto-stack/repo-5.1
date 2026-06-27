# Exercício 5.1 — SQL por prompt

**Aluno:** Aliendres Souto

Neste exercício o objetivo é escrever **prompts em português** que um LLM traduz
para consultas `SELECT`. O backend executa o SQL gerado sobre a sample database
do W3Schools (somente leitura) e compara o resultado com o gabarito.

## Base de dados

Sample database do W3Schools ("Try MySQL"). Tabelas usadas:

- **`Products`** (`ProductID`, `ProductName`, `SupplierID`, `CategoryID`, `Unit`, `Price`)
- **`Customers`** (`CustomerID`, `CustomerName`, `ContactName`, `Address`, `City`, `PostalCode`, `Country`)

## Tarefas

| # | Conceito | Pede |
|---|---|---|
| 1 | `SELECT` + `WHERE` | `ProductName` e `Price` dos produtos com `CategoryID = 1` |
| 2 | `COUNT` | quantos clientes têm `Country = 'France'` |
| 3 | `SUM` | soma de `Price` dos produtos com `CategoryID = 1` |
| 4 | `GROUP BY` | para cada `Country`, a contagem de clientes |
| 5 | `GROUP BY` + `SUM` | para cada `CategoryID`, a soma dos `Price` dos produtos |

## Validar

```bash
autograde validar 5.1
```
