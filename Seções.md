Listagem das seções disponíveis para concessão de acesso de usuário
## Listagem das seções disponíveis para concessão de acesso de usuário

END-POINT ESTÁTICO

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
        }
      ]
    }
  }
}
```