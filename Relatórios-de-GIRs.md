# Solicitando um novo relatório

### POST /v1/relatorios/

End-point para solicitação de um novo relatório de GIR
> section_id: relatorios | access_level: read

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401;
- Validar o input ou retornar status-code 406;
- Inserir o documento conforme o modelo [ReportModel](https://github.com/GrupoBRA/Gir-Doc/wiki/ReportModel), com situação "A"(Aberta)

Header:

> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:
  * Todos os campos da seção 'Body' devem estar presentes no payload;
  * Tipos de relatórios disponíveis (type) e seus filtros:
    - gir-analitico: todos os filtros estão disponíveis
Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Payload:

```Javascript
{
   "type":"gir-analitico",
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
    "gir_aporte": false, // Listar somente GIRs de aporte
    "gir_parcelamento": false // Listar somente GIRs de parcelamento
}
```

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "GirAPI": {
      "report_id": "{snowflake-id}"
    }
  }
}
```

Status-codes:
> 201 | 401 | 403 |

# Obtendo relatórios

### GET: /v1/relatorios/{types}/{offset}/{limit}/
End-point para listagem dos registros de relatórios solicitados

section_id: relatorios | access_level: read

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401;
- Verificar se existe na collection "report" ao menos um regitro para as chaves oid e oeid presente no token do usuário, senão retornar status-code 404;
- Retornar os dados dos registros encontrados conforme o modelo abaixo.

Header:

Authorizarion: Bearer {JWT}

Resposta:

```Javascript
{
  "success": true,
  "data": {
    "GirAPI": {
      "resultados": [
        {
          "id": "5218650135974101770",
          "uupfid": "4799192428953130775",
          "type": "gir-analitico",
          "promise": [
            {
              "status": "_done",
              "datetime": "2019-09-18 14:01:36",
              "file": {
                "file_url_pdf": "{bitly-shortened-url}",
                "file_url_original": "{s3-original-url}"
              }
            },
            {
              "status": "_progress",
              "datetime": "2019-09-18 13:50:03"
            },
            {
              "status": "_created",
              "datetime": "2019-09-18 13:46:15"
            }
          ],
          "params": {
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
          }
        }
      ],
      "total": 10,
      "next": false
    }
  }
}
```
Status-codes:
> 200 | 401 | 403 | 404

# Removendo um relatório

### DELETE /v1/relatorios/{report_id}/

End-point para desativar um reigistro de relatório
> section_id: relatorios | access_level: write

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401;
- Verificar se existe na collection gir um registro para a id informada na url, senão retornar status-code 405;
- Remover o documento de forma permanete da collection;

Header:

> Authorizarion: Bearer {JWT}

Body:
(empty)

Resposta:
(empty)

Status-codes:
> 204 | 401 | 403 | 405 | 406 |


# Layout do relatório

### Cabeçalho do arquivo
- Logomarca
- Entidade

### Tabela de dados
- Cabeçado da tabela
  * #
  * Mes/Ano
  * Vencimento
  * Valor Patronal(+)
  * Custo Sup.(+)
  * Restituições(-)
  * Valor Segurado(+)
  * Valor Total(=)
  * Valor Pago
  * Data
  * Saldo Devedor
  * Situação

### Resumo do Relatório(Última página)

Somando os valores de todas as GIRs listadas na tabela de dados:
- Total patronal
- Total do Custo Suplementar
- Restituições em favor do Patronal
- Total Segurado
- Total Geral
- Total Pago
- Total Saldo Devedor
- Número de Registros


### Filtros aplicados
Exibir de forma compacta todos os filtros utilizados neste relatório, logo

Conforme [este modelo](https://production-onxerp.s3.sa-east-1.amazonaws.com/documentacao/relatorio_analitico_gir.pdf) extraído do OnyxPrev.