Collection utilizada para armazenar os registros de relatórios agendados pelos usuários

```Javascript
{
  "_id": "5710203113542552427",
  "oid": "31eaa9725b433e348a387f897103dc",
  "uupfid": "5014908617876680755",
  "data_hora": "2021-07-27 18:54:15",
  "type": "gir-analitico",
  "promise": [
    {
      "status": "_created",
      "datetime": "2021-07-27 18:54:15"
    },
    {
      "status": "_progress",
      "datetime": "2021-07-27 18:54:15"
    },
    {
      "status": "_done",
      "datetime": "2021-07-27 18:54:15",
      "file": {
        "file_url_pdf": "{bitly-shortened-url}",
        "file_url_original": "{s3-original-url}"
      }
    }
  ],
  "params": {
    "oeid": "cf689cf4d8a27c752348c2cbb16371",
    "lotacao": [
      "{snowflake-id}"
    ],
    "pf_id": "{snowflake-id}",
    "data_emissao": {
      "start": "{date}",
      "end": "{date}"
    },
    "data_vencimento": {
      "start": "{date}",
      "end": "{date}"
    },
    "data_pagamento": {
      "start": "{date}",
      "end": "{date}"
    },
    "situacao": "A|P|Q",
    "tipo_quitacao": "P|S",
    "gir_aporte": false,
    "gir_parcelamento": false
  },
  "status": [
    {
      "active": true,
      "uupfid": "5014908617876680755",
      "data_hora": "2021-07-27 18:54:15"
    }
  ]
}
```