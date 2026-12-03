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

## Um Transformer resolve o abM melhor que uma RNN?

**Resposta curta:** nos meus números, não dá para dizer que sim. Os três modelos resolvem a minha variante
(gap 2, 4 símbolos) praticamente com 100% de acerto. O que os números sustentam é *como* o Transformer resolve
a tarefa, não que ele seja melhor que a RNN.

Todos os números abaixo vêm do `resultados.json` (uma seed por modelo).

### Os números da comparação

| modelo | parâmetros | acurácia (16 símbolos) | acurácia (40 símbolos) | 40 símbolos, alvo a 30+ passos do fim |
|---|---|---|---|---|
| Transformer | 17.444 | 1,0 | 1,0 | 1,0 |
| RNN simples | 13.028 | 1,0 | 0,9995 | 0,998 |
| LSTM | 16.100 | 1,0 | 1,0 | 1,0 |

Referências: acaso = 0,25; regra da maioria = 0,3945 (16 símbolos) e 0,341 (40 símbolos).

### O que os números sustentam

- **Os três modelos resolvem a minha variante.** Com 16 símbolos, todos acertam 100% em todas as faixas de
  distância entre a letra pedida e o fim da sequência. Nenhuma sequência de teste aparece no treino
  (`fracao_teste_no_treino = 0`), então o acerto não vem de decorar sequências.
- **O Transformer usa a letra pedida, e só ela.** No teste de troca, trocar a letra pedida muda a resposta
  para a nova letra em 100% das sequências, e trocar a vizinha muda 0%. Na camada 2, as duas cabeças da
  consulta do M dão 0,93 e 0,94 do peso à letra pedida, contra 0,0625 de uma atenção uniforme.
- **A posição é indispensável para o Transformer.** Sem codificação de posição, ele cai para 0,3865, quase
  o mesmo que a regra da maioria (0,3945), e concorda com ela em 79% das sequências. Com escala 0,1 fica
  em 0,377. A partir da escala 0,3 já chega a 0,991.
- **A única diferença medida é pequena e vai na direção esperada.** Com 40 símbolos, a RNN simples erra
  1 de 2.000 sequências, e esse erro está na faixa em que a letra pedida fica a 30 ou mais passos do fim.
  Isso é compatível com a ideia de que a RNN precisa carregar a informação passo a passo, enquanto o
  Transformer chega à letra pedida em um só passo de atenção. Mas é um erro só.

### O que os números não sustentam

- **"O Transformer é melhor que a RNN."** Com uma seed por modelo e todos perto de 100%, um erro em 2.000
  não basta para separar as arquiteturas. A tarefa, com gap 2, foi fácil demais para mostrar diferença.
- **"O Transformer aprendeu a regra geral 'gap posições antes do M'."** Treinado só com o M antes da
  posição 11, ele acerta 1,0 nas posições vistas e 0,261 nas novas, praticamente o acaso. Ele aprendeu onde
  olhar em cada posição que viu no treino, não um deslocamento relativo que funcione em qualquer posição.
  Esse teste não foi feito com a RNN, então também não dá para dizer qual das duas generaliza melhor para
  posições novas.
- **Que o resultado vale para outras variantes.** Foi um gap, um número de símbolos e uma seed.

### O que seria preciso para sustentar "o Transformer é melhor"

- várias seeds por modelo, comparando média e variação;
- uma variante mais difícil (gap maior, sequências mais longas) em que a RNN de fato comece a errar;
- o mesmo teste de posições não vistas aplicado também à RNN e à LSTM;
- o mesmo laço de treino e número de parâmetros parecido, como já acontece neste notebook.
