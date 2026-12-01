# Ponderada: um Transformer para o abM

**Nome:** Livia Cavalcanti Oliveira
**Matrícula:** A2025.1A.0165

## Como rodar os testes

```sh
python -m pip install -r requirements.txt
python -m pytest testes -q
```

## Variante

Matrícula `A2025.1A.0165` → `gap = 2`, `k = 4` símbolos (`abcd`), semente `509559`.

## Arquivos

- `modelo.py`: codificação de posição senoidal, atenção com várias cabeças e bloco do encoder (pré-normalização), implementados do zero.
- `analise.py`: regra da maioria e teste de troca.
- `ponderada.ipynb`: notebook executado, com as saídas.
- `resultados.json`: números gerados pelo notebook (usados no caderno).
- `caderno.pdf`: o caderno preenchido.
