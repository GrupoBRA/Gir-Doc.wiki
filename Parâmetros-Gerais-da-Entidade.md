## Params

### POST /v1/setting/entity/params/

Adiciona um novo registro de parâmetros para a Entidade
> section_id: entity_params | access_level: write


1. Verificar se existe na collection ["entity_params"](https://github.com/GrupoBRA/Gir-Doc/wiki/EntityParamsModel) um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

  * _Caso exista, retornar status code 409;_

2. Verificar se o usuário possui permissão para alteração deste recurso.

  * _Caso não possua, retornar status code 401;_

3. Atualizar o documento dos parâmetros da entidade, conforme os campos do payload.

Header:
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:

  * 'dia_vencimento_mensal' e 'tipo_vencimento',  sempre devem ser informados;

Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Body:
```Javascript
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
  "conta_corrente": "1535284-6"
}
```

Resposta:

> 201 | 401 | 403 | 404 | 406 |

### PATCH /v1/setting/entity/params/

Atualiza o registro de parâmetros para a Entidade
> section_id: entity_params | access_level: write

1. Verificar se existe na collection ["entity_params"](https://github.com/GrupoBRA/Gir-Doc/wiki/EntityParamsModel) um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

  * _Caso não exista, retornar status code 405;_

2. Verificar se o usuário possui permissão para alteração deste recurso.

  * _Caso não possua, retornar status code 401;_

3. Atualizar o documento dos parâmetros da entidade, conforme os campos do payload.

Header:
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:

  * 'dia_vencimento_mensal' e 'tipo_vencimento',  sempre devem ser informados;

Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Body:
```Javascript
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
  "conta_corrente": "1535284-6"
}
```

Resposta:

> 200 | 401 | 403 | 404 | 405 | 406 |
### GET /v1/setting/entity/params/

Lista os parâmetros para a Entidade
> section_id: entity_params | access_level: read

1. Verificar se existe na collection ["entity_params"](https://github.com/GrupoBRA/Gir-Doc/wiki/EntityParamsModel) um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

  * _Caso não exista, retornar status code 404;_

1. Verificar se o usuário possui permissão para acesso a este recurso.

  * _Caso não possua, retornar status code 401;_

3. Retornar os dados conforme o exemplo.

Header:
> Authorizarion: Bearer {JWT}


Body:
```Javascript
{
  "success": true,
  "data": {
    "GirAPI": {
      "dia_vencimento_mensal": 1,
      "tipo_vencimento": "C|S",
      "percentual_juros": 0.00,
      "tipo_calculo_juros": "M|D",
      "percentual_multa": 0.00,
      "legislacao_juros": "Lei Municipal 001/2020",
      "legislacao_multa": "Lei Municipal 001/2020",
      "banco": "077",
      "agencia": "0001",
      "conta_corrente": "1535284-6"
      "uupfid": "{snow_flake}",
      "data_hora": "2020-09-21 09:44:20"
    }
  }
}
```

Resposta:

> 200 | 401 | 403 | 404 
