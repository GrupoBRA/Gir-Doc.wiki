Collection utilizada para armazenar os dados de configurações de Guias de Recolhimento de uma entidade

```Javascript
{
  "oid": "{30-byte-hex}",
  "oeid": "{30-byte-hex}",
  "uupfid": "66eda041f016cc30f4987170ff0f9d",
  "data_hora": "2018-03-30T00:00:00.000Z",
  "history": [
    {
      "dia_vencimento_mensal": 1,
      "tipo_vencimento": "C|S",  // Corrente|Subsequente
      "percentual_juros": 0.00,
      "tipo_calculo_juros": "M|D", // por Mes|por dia(Pró-rata)
      "percentual_multa": 0.00,
      "legislacao_juros": "Lei Municipal 001/2020",
      "legislacao_multa": "Lei Municipal 001/2020",
      "banco": "077",
      "agencia": "0001",
      "conta_corrente": "1535284-6",
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z",
    }
  ]
}
```