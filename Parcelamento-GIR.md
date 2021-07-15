Ao quitar uma GIR de forma parcial, isto é, pagando um valor inferior à soma dos valores de contribuição Patronal e Segurado mais Custo Suplementar, uma nova GIR deve ser criada para quitação do valor remanescente, contendo as informações de valores e tipo de contribuição remanescente, conforme a parcela quitada.


### Patronal

Ao quitar somente a parcela patronal de uma GIR, uma nova GIR de parcelamento deve ser criada, com esses dados, os campos não mencionados devem ter ser valores copiados da GIR de origem

```Javascript
//Parcelamento
{
  "gir_origem": "{snowflake-id}", // Id da GIR de origem
  "valor_quitado_origem": 100.00, // Valor informado no momento da quitação
  "parte_quitada_origem": "P"

}
//History
{
  "numero": "001-2/2020", // O número recebe o sufixo "-2"
  "data_emissao": "2020-01-01", // Data de quitação
  "data_vencimento": "2020-01-10", // Mantém-se a data de vencimento da GIR original
  "valor_contribuicao_patronal": 0.00, // Por ter sido quitado, é lançado zerado
  "valor_contribuicao_segurado": 12100.00, // Valor igual ao da GIR de origem, pois não foi quitado
  "valor_custo_suplementar": 0.00, // Por ter sido quitado, é lançado zerado
  "valor_pago": 0.00 , // nullable quando situacao not in ('Q', 'P')
}
//Observacao
/**
Mantém-se o conteúdo original adicionando o seguinte texto:
Valor remanescente de Parcelamento da GIR: 001/2021
*/
```