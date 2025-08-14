### POST /v1/gir/

End-point para criação de um novo reigsotro de GIR
> section_id: gir | access_level: write

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401;
- Verificar se já existe uma GIR o com o mesmo número informado para entidade do usuário, caso exista, retornar status-code 409;
- Validar o input ou retornar status-code 406;
- Inserir o documento conforme o modelo [GIR](https://github.com/GrupoBRA/Gir-Doc/wiki/GirModel), com situação "A"(Aberta).

Header:

> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:
  * Todos os campos da seção 'Body' devem estar presentes no payload;
  * Somente os seguintes campos pode ser informados com valor null:
     * "lotacao_id"
     * "pf_id"
     * "servidor_id"
  * No entanto, os campos "pf_id" e "servidor_id" devem ser informados em conjunto com valor null para ambos ou string para ambos;
Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;


Body:

```Javascript
{
  "numero": "001",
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
  "valor_folha_bruta": 110000,00,
  "valor_custo_suplementar": 0.00,
  "valor_juros": 0.00,
  "valor_multas": 0.00,
  "valor_restituicoes": 0.00
}
```

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "GirAPI": {
      "gir_id": "{snowflake-id}"
    }
  }
}
```

Status-codes:
> 201 | 401 | 403 | 404 | 406 | 409


### POST /v1/gir/busca/{offset}/{limit}/

End-point para listagem e pesquisa de forma paginada dos registro de GIRs
> section_id: gir | access_level: read

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401;
- Recuperar todos os registros de GIR da entidade com status ativo, conforme o Token do usuário e parâmetros de busca:
   * Entidade - "oeid"
   * Lotação da GIR - "lotacao_id"
   * Número da  GIR - "numero"
   * Situação - situacao
   * Intervalo de Data de Emissão - data_emissao
   * Intervalo de Data de Vencimento - data_vencimento
   * pf_id vinculado à GIR - "pf_id"
- Verificar se existe ao menos 1(um) registro de GIR a ser listado, senão retornar status-code 404;
- Retornar os resultados encontrados de acordo com o modelo abaixo;

Header:
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Body:
```Javascript
/** 
   Todos os campos são opcionais, mas devem ser informados null ou vazios, quando o usuário ignorá-los.
*/

{
  "oeid": "{15-byte-hex}",
  "lotacao_id": "{snowflake_id}",
  "numero": "001",
  "situacao": "Q",
  "data_emissao": {
    "start": "2020-01-01",
    "end": "2020-01-31",
  },
  "data_vencimento": {
    "start": "2020-01-01",
    "end": "2020-01-31",
  },
  "pf_id": "{snowflake_id}",
}
```

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "GirAPI": {
      "resultados": [
        {
          "gir_id": "{snowflake_id}",
          "oeid": "{15-byte-hex}",
          "lotacao_id": "{snowflake_id}",
          "pf_id": "{snowflake_id}",
          "servidor_id": "{snowflake_id}",
          "numero": "001/2020",
          "mes": 1,
          "ano": 2020,
          "situacao": "A",
          "uupfid": "{snowflake_id}",
          "data_hora": "2018-03-30T00:00:00.000Z"
        }
      ],
      "total": 10,
      "next": false
    }
  }
}
```

Status-codes:
> 200 | 401 | 403 | 404 |


### GET /v1/gir/{gir_id}/

End-point para listagem de um registro específico de GIR
> section_id: gir | access_level: read

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401;
- Verificar se existe na collection gir um regitro para a id informada na url, senão retornar status-code 404;
- Retornar os dados conforme o modelo abaixo:

Header:
> Authorizarion: Bearer {JWT}

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "GirAPI": {
      "numero": "001/2020",
      "lotacao_id": "{snowflake-id}",
      "pf_id": null,
      "servidor_id": null,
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
      "valor_pago": 0.00  // ou null
      "observacoes": "{multi-line-text}",
      "situacao": "A",
      "parcelamento": {
        "gir_origem": "{snowflake-id}",
        "valor_quitado_origem": 0.00,
        "parte_quitada_origem": "P"
      },
      "uupfid": "{snowflake-id}",
      "data_hora": "2020-01-10 10:00:00"
    }
  }
}
```

Status-codes:
> 200 | 401 | 403 | 404 |


### PATCH /v1/gir/{gir_id}/

End-point para alteração de um reigistro de GIR
> section_id: gir | access_level: write

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401;
- Verificar se existe na collection gir um regitro para a id informada na url, senão retornar status-code 405;
- Validar o input ou retornar status-code 406;
- Verificar se já existe uma GIR o com o mesmo número informado para entidade do usuário, caso exista, retornar status-code 409;
- Atualizar o documento na collection GIR, conforme o payload;

Header:

> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:
  * Todos os campos da seção 'Body' devem estar presentes no payload;
  * Somente os seguintes campos pode ser informados com valor null:
     * "lotacao_id"
     * "pf_id"
     * "servidor_id"
  * No entanto, os campos "pf_id" e "servidor_id" devem ser informados em conjunto com valor null para ambos ou string para ambos;
Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;


Body:

```Javascript
{
  "numero": "001",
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
  "valor_folha_bruta": 110000,00,
  "valor_custo_suplementar": 0.00,
  "valor_juros": 0.00,
  "valor_multas": 0.00,
  "valor_restituicoes": 0.00
}
```

Resposta:
(empty)

Status-codes: 
> 200 | 401 | 403 | 404 | 405 | 406 | 409


### PATCH /v1/gir/{gir_id}/observacao/

End-point para alterar os dados do campo observacao de um reigistro de GIR
> section_id: gir | access_level: write

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401;
- Verificar se existe na collection gir um regitro para a id informada na url, senão retornar status-code 405;
- Validar o input ou retornar status-code 406;
- Adicionar mais um objeto no array "observacoes" contendo o texto informado pelo usuário, juntamente com o seu "uupfid" e data/hora de inserção;

Header:

> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:
  * O Campo "observacoes" deve conter uma string com 0(ZERO) caracteres ou mais;
Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;


Body:

```Javascript
{
  "observacao": "{multi-line-text|empty-string}"
}
```

Resposta:
(empty)

Status-codes:
> 200 | 401 | 403 | 404 | 405 | 406 | 409


### GET /v1/gir/{gir_id}/emitir/tipo/{tipo}/

End-point para impressão dos dados de um reigistro de GIR
> section_id: gir | access_level: read
 
- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401;
- Verificar se existe na collection gir um regitro para a id informada na url, senão retornar status-code 404;
- Verificar se a GIR encontrada possui valores condizentes com o tipo informado na URL, senão retornar status-code 405;
- Gerar um [arquivo PDF](https://github.com/GrupoBRA/Gir-Doc/wiki/Tipos-de-Emiss%C3%A3o-de-GIR#gir) contendo os dados da [GIR recalculada](https://github.com/GrupoBRA/Gir-Doc/wiki/Calcular-GIR), conforme o [tipo de emissão](https://github.com/GrupoBRA/Gir-Doc/wiki/Tipos-de-Emiss%C3%A3o-de-GIR) informado na url, enviar para S3 como arquivo temporário e retornar a url para download;
  * Ao recalcular a GIR em decorrência de juros e/ou multa, os valores devem ser atualizados no array 'history' contendo as informações do usuário que solicitou o recálculo;
  * Ao aplicar juros e/ou multa, a legalidade dos valores aplicados devem ser exibidas na seção observações, se estas informações estiverem inforados no [EntityParamsModel](https://github.com/GrupoBRA/Gir-Doc/wiki/EntityParamsModel) da Entidade.

Header:
> Authorizarion: Bearer {JWT}

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "GirAPI": {
      "url_arquivo": "{url-s3-temp-file}"
    }
  }
}
```

Status-codes:
> 200 | 401 | 403 | 404 | 406 | 409


### PATCH /v1/gir/{gir_id}/situacao/

End-point para alterar a situação de um reigistro de GIR
> section_id: gir | access_level: write

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401;
- Verificar se existe na collection gir um regitro para a id informada na url, senão retornar status-code 405;
- Validar o input ou retornar status-code 406;
- Adicionar mais um objeto no array "situacao" contendo os dados informado pelo usuário, juntamente com o seu "uupfid" e data/hora de inserção;
- Se a situação informada for 'P', isto indica que esta GIR foi paga 'parcialmente' e uma nova GIR deve ser gerada com o saldo remanescente deste, conforme descrito [nesta seção](https://github.com/GrupoBRA/Gir-Doc/wiki/Parcelamento-GIR).

Header:

> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:
  * O Campo "situacao" deve ser do tipo string(1);
  * O campo "data_pagamento" deve ser do tipo date;
  * O campo "valor_pago" é obrigatório quando 'situacao' for 'Q' ou 'P' e deve ser do tipo float(10,2);
  * O campo "parcela_quitacao" é obrigatório quando 'situacao' for 'Q' ou 'P' e deve ser do tipo string(1);

Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;


Body:

```Javascript
{
  "situacao": "A|Q|P",
  "data_pagamento": "2020-04-10",
  "valor_pago": 1000.00,
  "parcela_quitacao": "P|S"
}
```

Resposta:
(empty)

Status-codes:
> 200 | 401 | 403 | 404 | 406 | 409



### DELETE /v1/gir/{gir_id}/

End-point para desativar um reigistro de GIR
> section_id: gir | access_level: write

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401;
- Verificar se existe na collection gir um regitro para a id informada na url, senão retornar status-code 405;
- Adicionar mais um objeto no array "status" com o valor 'false' para o campo 'active', juntamente com o "uupfid" do usuário e data/hora de inserção;

Header:

> Authorizarion: Bearer {JWT}

Body:
(empty)

Resposta:
(empty)

Status-codes:
> 204 | 401 | 403 | 405 | 406 |


### POST /v1/gir/calcular/

End-point para o cálculo parcial de uma GIR, com base nos inputs do usuário
> section_id: gir | access_level: write

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401;
- Validar o input ou retornar status-code 406;
- Retornar os dados do cálculo, conforme [estas instruções](https://github.com/GrupoBRA/Gir-Doc/wiki/Calcular-GIR), porém considerando apenas os dados do payload, sem inserir ou consultar dados no GirModel.

Header:

> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:
  * Todos os campos da seção 'Body' devem estar presentes no payload, exceto `lotacao_id` que é opcional;
Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;


Body:

```Javascript
{
  "lotacao_id": "6781625558810569381",
  "data_vencimento": "2020-01-10",
  "valor_folha_base": 110000.00,
  "valor_folha_bruta": 110000,00,
  "data_emissao": "2025-08-14"
}
```

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "GirAPI": {
      "valor_contribuicao_patronal": 24200.00,
      "valor_contribuicao_segurado": 12100.00,
      "valor_custo_suplementar": 750.00,
      "valor_juros": 0.00,
      "valor_multas": 0.00
    }
  }
}
```

Status-codes:
> 200 | 401 | 403 | 404 |


### GET /v1/gir/numero/

Retorna e reserva o número disponível para criação do próximo registro de GIR
> section_id: gir | access_level: write

- Verificar se o usuário possui permissão para acessar este recurs, senão retornar status-code 401
- Recuperar o próximo número de GIR para a entidade do usuário e reservar este número para que na próxima requisição a este end-point ele não esteja mais disponível.
- Retornar os dados conforme o modelo abaixo:

Header: 
> Authorizarion: Bearer {JWT}

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "GirAPI": {
      "numero": "001"
    }
  }
}
```

Status-codes:
> 200 | 401 | 403 


### HEAD /v1/gir/numero/{numero}/disponibilidade/

End-point para verificar a disponibilidade de um número
> section_id: gir | access_level: read

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401;
- Verificar a disponibilidade do número informado na URL, caso já esteja em uso, reotrnar status-code 409;

Header:

> Authorizarion: Bearer {JWT}

Body:
(empty)

Resposta:
(empty)

Status-codes:
> 200 | 401 | 403 | 409 |
