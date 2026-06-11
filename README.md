# Teste Unitário com Python e PyUnit

Projeto desenvolvido como atividade prática da disciplina de Engenharia de Software (UFLA).  
Baseado nas instruções do repositório do professor: [johnatan-si/engenharia-software](https://github.com/johnatan-si/engenharia-software/tree/main).

---

## Estrutura do projeto

```
teste-unitario-python/
│
├── calculadora.py        # Funções da calculadora
├── test_calculadora.py   # Testes unitários com unittest
└── README.md
```

---

## Funções implementadas (`calculadora.py`)

| Função | Descrição |
|---|---|
| `somar(a, b)` | Retorna a soma de dois números |
| `subtrair(a, b)` | Retorna a subtração de dois números |
| `multiplicar(a, b)` | Retorna a multiplicação de dois números |
| `dividir(a, b)` | Retorna a divisão; lança `ZeroDivisionError` se `b == 0` |
| `potencia(a, b)` | Retorna `a` elevado à potência `b` |
| `calcular_media(lista)` | Retorna a média da lista; lança `ValueError` se vazia |

---

## Como executar os testes

Pré-requisitos: Python 3 instalado.

```bash
python3 -m unittest discover
```

Saída esperada:

```
----------------------------------------------------------------------
Ran 14 tests in 0.000s

OK
```

---

## Atividade 1 — TesteUnitario-1.md

Implementação manual dos testes unitários usando `unittest` / PyUnit, cobrindo:

- casos normais (entradas válidas);
- casos de borda (zero, negativos, lista com um elemento);
- casos de erro / exceção (`ZeroDivisionError`, `ValueError`).

---

## Atividade 2 — Teste-Unitario-IA.md

### Função escolhida

`calcular_media(lista)`

### Prompt utilizado

```text
Atue como um professor de Teste de Software.

Tenho a seguinte função Python:

def calcular_media(lista):
    if len(lista) == 0:
        raise ValueError("A lista não pode estar vazia.")
    return sum(lista) / len(lista)

Quero criar testes unitários usando unittest.

Liste pelo menos 6 cenários de teste para essa função, incluindo:
- lista com números inteiros;
- lista com números decimais;
- lista com números negativos;
- lista com apenas um elemento;
- lista com zeros;
- lista vazia gerando ValueError.

Para cada cenário, informe:
- nome do cenário;
- entrada;
- resultado esperado;
- tipo do cenário: caso normal, caso de borda ou caso de erro.

Não gere código ainda.
```

### Cenários sugeridos pela IA

| ID | Cenário | Entrada | Resultado esperado | Tipo |
|---|---|---|---|---|
| T01 | Média de inteiros positivos | `[10, 8, 6]` | `8` | normal |
| T02 | Média de decimais | `[2.5, 7.5]` | `5.0` | normal |
| T03 | Média com negativos | `[-2, -4, -6]` | `-4` | normal |
| T04 | Lista com um elemento | `[10]` | `10` | borda |
| T05 | Lista com zeros | `[0, 0, 0]` | `0` | borda |
| T06 | Lista vazia | `[]` | `ValueError` | erro |

### Análise dos cenários

Todos os 6 cenários foram aceitos — as entradas são válidas, os resultados esperados estão matematicamente corretos e cobrem os casos mais relevantes da função.

### Código final dos testes (com `subTest`)

```python
def test_calcular_media_com_subtest(self):
    casos = [
        ([10, 8, 6], 8),
        ([2.5, 7.5], 5.0),
        ([-2, -4, -6], -4),
        ([10], 10),
        ([0, 0, 0], 0),
    ]
    for lista, esperado in casos:
        with self.subTest(lista=lista):
            self.assertEqual(calcular_media(lista), esperado)

def test_calcular_media_lista_vazia(self):
    with self.assertRaises(ValueError):
        calcular_media([])
```

### Resultado da execução

```
----------------------------------------------------------------------
Ran 14 tests in 0.000s

OK
```
