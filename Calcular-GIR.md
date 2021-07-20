# Patronal

Valores envolvidos:
   * Contribuição patronal
   * Custo suplementar
   * Restituições
   * Data de vencimento
   * Juros
   * Multas

1. Soma-se os valores de Contribuição patronal e Custo sumplementar para obter o sub-total;
2. Deduz-se do sub-total obtido no passo anterior, o valor das Restituições;
3. Se a data de vencimento já tiver sido excedida:
   * calcula-se o valor da multa a partir do subtotal;
   * calcula-se o valor dos [juros conforme a configuração da Entidade](https://github.com/GrupoBRA/Gir-Doc/wiki/Calcular-GIR#c%C3%A1lculo-de-juros) a partir do sub-total;
4. O valor total da GIR é obtido com a soma dos valores da operações 1 e 2;

Obs.: Os demais valores não envolvidos neste cálculo devem ser exibidos zerados na GIR.

# Segurado

Valores envolvidos:
   * Contribuição segurado
   * Restituições
   * Data de vencimento
   * Juros
   * Multas

1. Obtem-se o valor de Contribuição do Segurado como sub-total;
2. Deduz-se do sub-total obtido no passo anterior, o valor das Restituições;
3. Se a data de vencimento já tiver sido excedida:
   * calcula-se o valor da multa a partir do subtotal;
   * calcula-se o valor dos [juros conforme a configuração da Entidade](https://github.com/GrupoBRA/Gir-Doc/wiki/Calcular-GIR#c%C3%A1lculo-de-juros) a partir do sub-total;
4. O valor total da GIR é obtido com a soma dos valores da operações 1 e 2;

Obs.: Os demais valores não envolvidos neste cálculo devem ser exibidos zerados na GIR.

# Completa

Valores envolvidos:
   * Contribuição patronal
   * Contribuição segurado
   * Custo suplementar
   * Restituições
   * Data de vencimento
   * Juros
   * Multas

1. Soma-se os valores de Contribuição patronal, Contribuição segurado e Custo sumplementar para obter o sub-total;
2. Deduz-se do sub-total obtido no passo anterior, o valor das Restituições;
3. Se a data de vencimento já tiver sido excedida:
   * calcula-se o valor da multa a partir do subtotal;
   * calcula-se o valor dos [juros conforme a configuração da Entidade](https://github.com/GrupoBRA/Gir-Doc/wiki/Calcular-GIR#c%C3%A1lculo-de-juros) a partir do sub-total;
4. O valor total da GIR é obtido com a soma dos valores da operações 1 e 2;

Obs.: Os demais valores não envolvidos neste cálculo devem ser exibidos zerados na GIR.

# Aporte

Valores envolvidos:
   * Aporte

1. Considera-se como sub-total e total os valores de aporte, não se aplicando juros, multa ou restituições.

Obs.: Os demais valores não envolvidos neste cálculo devem ser exibidos zerados na GIR.


## Cálculo de Juros

1. Mensal
  * O sub-total da GIR é acrescido em x% a cada 30 dias após o vencimento, onde x é o percentual de juros informado em [EntityParams](https://github.com/GrupoBRA/Gir-Doc/wiki/EntityParamsModel).

2. Diário/Pró-rata
  * O sub-total da GIR é acrescido em x% a cada 1(HUM) dia(s) após o vencimento, onde x é o percentual de juros informado em [EntityParams](https://github.com/GrupoBRA/Gir-Doc/wiki/EntityParamsModel).