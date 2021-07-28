# Entidade

### Criação

 * [Criar Entidade](https://github.com/GrupoBRA/Gir-Doc/wiki/Configura%C3%A7%C3%B5es#post-v1settingentity)
 * [Atualizar Entidade](https://github.com/GrupoBRA/Gir-Doc/wiki/Configura%C3%A7%C3%B5es#patch-v1settingentity)
 * [Listar Entidade](https://github.com/GrupoBRA/Gir-Doc/wiki/Configura%C3%A7%C3%B5es#get-v1settingentity)

### Administração

 * [Adicionar Admin](https://github.com/GrupoBRA/Gir-Doc/wiki/Configura%C3%A7%C3%B5es#post-v1settingentityadminuupfid)
 * [Remover Admin](https://github.com/GrupoBRA/Gir-Doc/wiki/Configura%C3%A7%C3%B5es#del-v1settingentityadminuupfid)
 * [Permissão para Usuário](https://github.com/GrupoBRA/Gir-Doc/wiki/Configura%C3%A7%C3%B5es#post-v1settingentityaccessuupfid)
 * [Lista Usuários da Entidade](https://github.com/GrupoBRA/Gir-Doc/wiki/Configura%C3%A7%C3%B5es#get-v1settingentityaccess)
 * [Lista Entidade para Qualquer Usuário](https://github.com/GrupoBRA/Gir-Doc/wiki/Configura%C3%A7%C3%B5es#get-v1settingentityuser)
 * [Alterar permissão do Usuário](https://github.com/GrupoBRA/Gir-Doc/wiki/Configura%C3%A7%C3%B5es#patch-v1settingentityaccessuupfid)
 * [Remove Usuário da Entidade](https://github.com/GrupoBRA/Gir-Doc/wiki/Configura%C3%A7%C3%B5es#del-v1settingentityaccessuupfid)

## Parâmetros Gerais(EntityParams)

- [Inserir](https://github.com/GrupoBRA/Gir-Doc/wiki/Par%C3%A2metros-Gerais-da-Entidade#post-v1settingentityparams)
- [Listar](https://github.com/GrupoBRA/Gir-Doc/wiki/Par%C3%A2metros-Gerais-da-Entidade#get-v1settingentityparams)
- [Alterar](https://github.com/GrupoBRA/Gir-Doc/wiki/Par%C3%A2metros-Gerais-da-Entidade#patch-v1settingentityparams)

## Guias de Recolhimento

### Cadastro

- [Inserir](https://github.com/GrupoBRA/Gir-Doc/wiki/Guias-de-Informa%C3%A7%C3%A3o-e-Recolhimento#post-v1gir)
- [Listar](https://github.com/GrupoBRA/Gir-Doc/wiki/Guias-de-Informa%C3%A7%C3%A3o-e-Recolhimento#get-v1girgir_id)
- [Pesquisar](https://github.com/GrupoBRA/Gir-Doc/wiki/Guias-de-Informa%C3%A7%C3%A3o-e-Recolhimento#post-v1girbuscaoffsetlimit)
- [Alterar](https://github.com/GrupoBRA/Gir-Doc/wiki/Guias-de-Informa%C3%A7%C3%A3o-e-Recolhimento#patch-v1girgir_id)
- [Observações](https://github.com/GrupoBRA/Gir-Doc/wiki/Guias-de-Informa%C3%A7%C3%A3o-e-Recolhimento#patch-v1girgir_idobservacao)
- [Remover](https://github.com/GrupoBRA/Gir-Doc/wiki/Guias-de-Informa%C3%A7%C3%A3o-e-Recolhimento#del-v1girgir_id)

### Numeração

- [Próximo número](https://github.com/GrupoBRA/Gir-Doc/wiki/Guias-de-Informa%C3%A7%C3%A3o-e-Recolhimento#get-v1girnumero)
- [Verifica disponibilidade de número](https://github.com/GrupoBRA/Gir-Doc/wiki/Guias-de-Informa%C3%A7%C3%A3o-e-Recolhimento#head-v1girnumeronumerodisponibilidade)

### Operações
- [Adicionar observação](https://github.com/GrupoBRA/Gir-Doc/wiki/Guias-de-Informa%C3%A7%C3%A3o-e-Recolhimento#patch-v1girgir_idobservacao)
- [Emitir GIR](https://github.com/GrupoBRA/Gir-Doc/wiki/Guias-de-Informa%C3%A7%C3%A3o-e-Recolhimento#get-v1girgir_idemitirtipotipo)
- [Quitar](https://github.com/GrupoBRA/Gir-Doc/wiki/Guias-de-Informa%C3%A7%C3%A3o-e-Recolhimento#patch-v1girgir_idsituacao)
- [Cálculo avulso](https://github.com/GrupoBRA/Gir-Doc/wiki/Guias-de-Informa%C3%A7%C3%A3o-e-Recolhimento#post-v1gircalcular)

### Especificações

- [Instruções de cálculo](https://github.com/GrupoBRA/Gir-Doc/wiki/Calcular-GIR)
- [Tipos de emissão](https://github.com/GrupoBRA/Gir-Doc/wiki/Tipos-de-Emiss%C3%A3o-de-GIR)
- [Modelo de impressão](https://github.com/GrupoBRA/Gir-Doc/wiki/Tipos-de-Emiss%C3%A3o-de-GIR#gir)
- [Parcelamento](https://github.com/GrupoBRA/Gir-Doc/wiki/Parcelamento-GIR)

### Relatórios
- [Solicitação](https://github.com/GrupoBRA/Gir-Doc/wiki/Relat%C3%B3rios-de-GIRs#post-v1relatorios)
- [Acompanhamento](https://github.com/GrupoBRA/Gir-Doc/wiki/Relat%C3%B3rios-de-GIRs#get-v1relatoriostypesoffsetlimit)
- [Remoção](https://github.com/GrupoBRA/Gir-Doc/wiki/Relat%C3%B3rios-de-GIRs#delete-v1relatoriosreport_id)
- [Layout](https://github.com/GrupoBRA/Gir-Doc/wiki/Relat%C3%B3rios-de-GIRs#layout-do-relat%C3%B3rio)


# Miscellaneous

- [Seções](https://github.com/GrupoBRA/Gir-Doc/wiki/Se%C3%A7%C3%B5es)
- [Permissões](https://github.com/GrupoBRA/Gir-Doc/wiki/Permiss%C3%B5es)


# Models

 * [EntityModel](https://github.com/GrupoBRA/Gir-Doc/wiki/EntityModel)
 * [EntityParmsModel](https://github.com/GrupoBRA/Gir-Doc/wiki/EntityParamsModel)
 * [GirModel](https://github.com/GrupoBRA/Gir-Doc/wiki/GirModel)
 * [SystemModel](https://github.com/GrupoBRA/Gir-Doc/wiki/SystemModel)
 * [NextNumberModel](https://github.com/GrupoBRA/Gir-Doc/wiki/NextNumberModel)
 * [ReportModel](https://github.com/GrupoBRA/Gir-Doc/wiki/ReportModel)
