## Criação, administração e permissão de acesso à Entidade

### POST /v1/setting/entity/

Cria a entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário.

    * _Caso exista, retornar status code 409, pois uma entidade não pode ser duplicada;_

2. Inserir a entidade conforme o [modelo](https://github.com/GrupoBRA/Gir-Doc/wiki/EntityModel), registrando o usuário autor da requisição como administrador da entidade.

3. Enviar requisição adicional para o [end-point](https://github.com/GrupoBRA/Rh-Doc/wiki/Entity-Setting#post-v1settingentity), na RhAPI ignorando o retorno.

Header:
> Authorizarion: Bearer {JWT}

Body:
(empty)

Resposta:

> 201 | 403 | 409 

### GET /v1/setting/entity/

Lista os dados da entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;
  
    * _Não existindo, retornar status code 404;_
  
2. Verificar no documento localizado no passo 1, se o uupfid do token do usuário está no array "admin" e com status ativo;

    * _Caso contrário, retornar status code 401;_

3. Listar os dados do documento localizado no passo 1 conforme o exemplo abaixo. No caso do array access, listar apenas os registros que se encontram com status ativo e destes, apenas as sections para as quais o uupfid propietário esteja com status ativo.

4. Caso exista no array "access" um usuário ativo com a "section_id" "permissoes", este deve ser listado na posição 0(ZERO) do array abaixo e deve conter no mesmo nível da chave "uupfid", a chave "super_user" com valor true.



Header:
> Authorizarion: Bearer {JWT}
 
Resposta:

```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "created": {
        "uupfid": "66eda041f016cc30f4987170ff0f9d",
        "data_hora": "2018-03-30T00:00:00.000Z"
      },
      "admin": [
        {
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "created": {
            "uupfid": "66eda041f016cc30f4987170ff0f9d",
            "data_hora": "2018-03-30T00:00:00.000Z"
          },
          "updated": {
            "uupfid": "66eda041f016cc30f4987170ff0f9d",
            "data_hora": "2018-03-30T00:00:00.000Z"
          }
        }
      ],
      "access": [
        {
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "super_user": true,
          "sections": {
            "processo": {
              "value": "read|write",
              "updated": {
                "uupfid": "66eda041f016cc30f4987170ff0f9d",
                "data_hora": "2018-03-30T00:00:00.000Z"
              }
            }
          }
        }
      ]
    }
  }
}
```
> 200 | 401 | 404

### POST /v1/setting/entity/admin/{uupfid}/

Registra um usuário como admin da entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;
  
    * _Não existindo, retornar status code 404;_
  
2. Verificar no documento localizado no passo 1, se o uupfid do token do usuário está no array "admin" e com status ativo;

    * _Caso contrário, retornar status code 401;_

3. Verificar no documento localizado no passo 1, se o "uupfid" informado na url está no array "admin" e com status ativo;

    * _Caso esteja, retornar status code 409;_

4. Inserir o "uupfid" informado na url no array "admin" do documento localizado no passo 1, conforme o [modelo](https://github.com/GrupoBRA/Gir-Doc/wiki/EntityModel).

Header:
> Authorizarion: Bearer {JWT}

Body:
(empty)

Resposta:

> 201 | 401 | 403 | 404 | 405 |

### DEL /v1/setting/entity/admin/{uupfid}/
Revoga a permissão de administrador de usuário da entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;
  
   * _Não existindo, retornar status code 404;_
  
2. Verificar no documento localizado no passo 1, se o uupfid do token do usuário está no array "admin" e com status ativo;

   * _Caso contrário, retornar status code 401;_

3. Verificar no documento localizado no passo 1, se o "uupfid" informado na url está no array "admin" e com status ativo;

   * _Caso não esteja, retornar status code 405;_

4. Verificar no documento localizado no passo 1, se o "uupfid" informado na url é o mesmo do token;

   * _Caso seja, retornar também status code 405;_

5. Desativar o registro referente ao "uupfid" informado na url.

Header:
> Authorizarion: Bearer {JWT}

Body:
(empty)

Resposta:

> 204 | 401 | 403 | 404 | 405 |

### POST /v1/setting/entity/access/{uupfid}/
Concede permissão de acesso a um usuário na entidade

> section_id: permissoes | access_level: write

1. Checar se o usuário possui permissão para esta operação de acordo estas [instruções](https://github.com/GrupoBRA/Gir-Doc/wiki/Permiss%C3%B5es).

    * _Caso não possua, retornar status code 401;_*

2. Recuperar na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

3. Verificar no documento localizado no passo 2, se para o "uupfid" informado na url existe um objeto no array "access", e se neste existe um objeto "section" com a "section_id" informada no payload e com status ativo;

   * _Caso exista, retornar status code 405;_

4. Se a "section_id" informada no payload for "permissoes", verificar no array "access" do documento localizado no passo 2 se existe algum usuário ativo com permissão de nível "write" para esta seção;

   * _Caso exista, retornar status code 409;_

5. Inserir o objeto "section" para o "uupfid" informado na url conforme o [exemplo](https://github.com/GrupoBRA/Gir-Doc/wiki/EntityModel).

Header:
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:

  * Nenhum dos campos pode ser vazio;
  * O valor para o campo "section_id" deve ser um dos listados neste [end-point](https://github.com/GrupoBRA/Gir-Doc/wiki/Se%C3%A7%C3%B5es);
  * Os valores permitidos para o campo "access_level" são "read", "write" ou "none";
 
Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;


Body:
```Javascript
{
    "section_id": "gir",
    "access_level": "write"
}
```

Resposta:

> 201 | 401 | 403 | 404 | 405 | 406 | 409

### GET /v1/setting/entity/access/
Lista os usuários ativos da entidade

> section_id: permissoes | access_level: write

1. Checar se o usuário possui permissão para esta operação de acordo estas [instruções](https://github.com/GrupoBRA/Gir-Doc/wiki/Permiss%C3%B5es).

    * _Caso não possua, retornar status code 401;_*

2. Recuperar na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário e verificar se neste documento existe ao menos um registro ativo no array access;

     * _Caso não exista, retornar status code 404;_

3. Listar os dados do array "access" de acordo com o exemplo a seguir;

4. Caso exista no array "access" um usuário ativo com a "section_id" "permissoes", este deve ser listado na posição 0(ZERO) do array abaixo e deve conter no mesmo nível da chave "uupfid", a chave "super_user" com valor true.

Header:
> Authorizarion: Bearer {JWT}

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": [
      {
        "uupfid": "66eda041f016cc30f4987170ff0f9d",
        "super_user": true,
        "sections": {
          "gir": {
            "value": "read|write",
            "updated": {
              "uupfid": "66eda041f016cc30f4987170ff0f9d",
              "data_hora": "2018-03-30T00:00:00.000Z"
            }
          }
        }
      }
    ]
  }
}
```
> 200 | 401 | 403 | 404 

### PATCH /v1/setting/entity/access/{uupfid}/
Altera o nível de permissão de acesso concedida a um usuário na entidade

> section_id: permissoes | access_level: write

1. Checar se o usuário possui permissão para esta operação de acordo estas [instruções](https://github.com/GrupoBRA/Gir-Doc/wiki/Permiss%C3%B5es).

    * _Caso não possua, retornar status code 401;_*

2. Recuperar na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

3. Verificar no documento localizado no passo 1, se para o "uupfid" informado na url existe um objeto no array "access", e se neste existe um objeto "section" com a "section_id" informada no payload e com status ativo;

   * _Caso não exista, retornar status code 405;_

4. Se a “section_id” informada no payload for “permissoes”, verificar no array “access” do documento localizado no passo 2 se existe algum usuário ativo com permissão de nível “write” para esta seção;

   * _Caso exista, retornar status code 409;_

5. Atualizar o objeto "section" para o "uupfid" informado na url com o "access_level" informado no payload.

Header:
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:

  * Nenhum dos campos pode ser vazio;
  * O valor para o campo "section_id" deve ser um dos listados neste [end-point](https://github.com/GrupoBRA/Gir-Doc/wiki/Se%C3%A7%C3%B5es);
  * Os valores permitidos para o campo "access_level" são "read", "write" ou "none";
 
Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Body:
```Javascript
{
    "section_id": "eventos",
    "access_level": "write"
}
```

Resposta:

> 200 | 401 | 403 | 404 | 405 | 406 | 409

### DEL /v1/setting/entity/access/{uupfid}/
Desativa um usuário da entidade.

> section_id: permissoes | access_level: write

1. Checar se o usuário possui permissão para esta operação de acordo estas [instruções](https://github.com/GrupoBRA/Gir-Doc/wiki/Permiss%C3%B5es).

    * _Caso não possua, retornar status code 401;_*

2. Recuperar na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

3. Verificar no documento localizado no passo 2, se para o "uupfid" informado na url existe um objeto no array "access",

   * _Caso não exista, retornar status code 404;_

4. Verificar se o objeto localizado no passo 3 encontra-se com status ativo;

   * _Caso contrário, retornar status code 405;_

5. Desativar o registro referente ao "uupfid" informado na url.

Header:
> Authorizarion: Bearer {JWT}

Body:
(empty)

Resposta:

> 204 | 401 | 403 | 404 | 405

### GET /v1/setting/entity/user/

Lista os dados da entidade para todos os usuários, independente do nível de permissão

1. Checar se o usuário possui permissão para esta operação de acordo estas [instruções](https://github.com/GrupoBRA/Gir-Doc/wiki/Permiss%C3%B5es).

    * _Caso não possua, retornar status code 401;_*

2. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;
  
    * _Não existindo, retornar status code 404;_
  
3. Listar os dados do documento localizado no passo 1 conforme o exemplo abaixo. No caso do array access, listar apenas o ojeto section correspondente ao "uupfid" do token do usuário e deste listar somente as "sections" para as quais o "uupfid" propietário esteja com status ativo. Caso o "uupfid" não esteja presente no array "access" ou não possua nenhuma "section" ativa, listar um objeto vazio na posição "section" e property "admin", contendo esta informação.

Header:
> Authorizarion: Bearer {JWT}
 
Resposta:

```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "created": {
        "uupfid": "66eda041f016cc30f4987170ff0f9d",
        "data_hora": "2018-03-30T00:00:00.000Z"
      },
      "access": {
        "uupfid": "66eda041f016cc30f4987170ff0f9d",
        "admin": false,
        "sections": {
          "processos": {
            "access_level": {
              "value": "read|write",
              "updated": {
                "uupfid": "66eda041f016cc30f4987170ff0f9d",
                "data_hora": "2018-03-30T00:00:00.000Z"
              }
            }
          }
        }
      }
    }
  }
}
```
> 200|403|404
