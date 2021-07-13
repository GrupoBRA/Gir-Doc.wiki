Listagem das seções disponíveis para concessão de acesso de usuário, a partir [deste model](https://github.com/GrupoBRA/Gir-Doc/wiki/SystemModel).

### GET /v1/system/

```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "sections": [
        {
          "id": "gir",
          "name": "Guias de Recolhimento",
          "descricao": "Gestão da emissão e controle das Guias de Recolhimento"
        },
        {
          "id": "relatorios",
          "name": "Relatório de Guias",
          "descricao": "Emissão de relatórios sobre as Guias de Recolhimento"
        },
        {
          "id": "entity_params",
          "name": "Parâmetros da Entidade sobre GIRs",
          "descricao": "Gestão dos parâmetros gerais de relativos à emissão de GIRs nesta Entidade"
        }
      ]
    }
  }
}
```