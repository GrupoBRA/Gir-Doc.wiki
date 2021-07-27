Collection utilizada para armazenar os dados de uma Guia de Recolhimento


```Javascript
{
  "oid": "{30-byte-hex}",
  "oeid": "{30-byte-hex}",
  "uupfid": "66eda041f016cc30f4987170ff0f9d",
  "data_hora": "2018-03-30T00:00:00.000Z",
  "parcelamento": {
    "gir_origem": "{snowflake-id}", // nullable
    "valor_quitado_origem": 0, // nullable
    "parte_quitada_origem": "P|S" // Enum: Patronal|Segurado
  },
  "history": [
    {
      "numero": "001/2020",
      "lotacao_id": "{snowflake-id}", // nullable
      "pf_id": "{snowflake-id}", //nullable
      "servidor_id": "{snowflake-id}", // nullable
      "segurados": 10,
      "mes": 1,
      "ano": 2020,
      "data_emissao": "2020-01-01",
      "data_vencimento": "2020-01-10",
      "valor_contribuicao_patronal": 24200.00,
      "valor_contribuicao_segurado": 12100.00,
      "valor_aporte": 0,
      "valor_folha_base": 110000.00,
      "valor_folha_bruta": 110000.00,
      "valor_custo_suplementar": 0.00,
      "valor_juros": 0.00,
      "valor_multas": 0.00,
      "valor_restituicoes": 0.00,
      "valor_pago": 0.00, // nullable quando situacao not in ('Q', 'P')
      "data_pagamento": "2020-04-10" // nullable quando situacao not in ('Q', 'P')
    }
  ],
  "observacoes": [
    {
      "observacao": "Texto livre",
      "uupfid": "{snowflake_id}",
      "daa_hora": "2020-01-01 00:00:00"
    }
  ],
  "situacao": [
    {
      "situcao": "A|Q|P", // Enum: Aberta|Quitada|Parcial
      "uupfid": "{snowflake_id}",
      "daa_hora": "2020-01-01 00:00:00"
    }
  ],
  "status": [
    {
      "active": true,
      "uupfid": "{snowflake_id}",
      "daa_hora": "2020-01-01 00:00:00"
    }
  ]
}
```
