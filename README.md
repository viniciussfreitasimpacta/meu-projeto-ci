# Laboratório Prático – GitHub Actions com act

## Descrição

Este projeto simula a criação e execução de pipelines de CI/CD localmente utilizando a ferramenta `act`, que usa Docker para reproduzir o ambiente do GitHub Actions.

---

## Parte 2 – Validação do Primeiro Workflow

Foi criado um workflow simples (`01-hello-local.yml`) com um job chamado `teste-basico`.

### Saída do comando `act -l`

```
Stage  Job ID             Job name           Workflow name       Workflow file              Events                
0      teste-basico       teste-basico       Hello Local         01-hello-local.yml         workflow_dispatch,push
```

### Conclusão

O job `teste-basico` está no Stage 0, pois não possui dependências (`needs`).

---

## Parte 3 – Validação do Pipeline (DAG)

Foi criado o workflow `02-pipeline-principal.yml` com quatro jobs:

* setup-e-lint
* testes-unitarios
* scan-de-seguranca
* build-e-deploy

### Saída do comando `act -l`

```
Stage  Job ID             Job name           Workflow name       Workflow file              Events                
0      teste-basico       teste-basico       Hello Local         01-hello-local.yml         workflow_dispatch,push
0      setup-e-lint       setup-e-lint       Pipeline Principal  02-pipeline-principal.yml  push                  
1      testes-unitarios   testes-unitarios   Pipeline Principal  02-pipeline-principal.yml  push                  
1      scan-de-seguranca  scan-de-seguranca  Pipeline Principal  02-pipeline-principal.yml  push                  
2      build-e-deploy     build-e-deploy     Pipeline Principal  02-pipeline-principal.yml  push
```

### Conclusão

O pipeline foi configurado corretamente com um DAG (Grafo Direcionado Acíclico), respeitando as dependências:

* setup-e-lint executa primeiro (Stage 0)
* testes-unitarios e scan-de-seguranca executam em paralelo (Stage 1)
* build-e-deploy executa por último (Stage 2)

---

## Parte 4 – Execução e Paralelismo

### Como comprovar que os jobs rodaram em paralelo?

É possível comprovar o paralelismo observando a saída do terminal durante a execução do act.

Os jobs testes-unitarios e scan-de-seguranca:

* Iniciam ao mesmo tempo
* Apresentam logs intercalados no terminal
* São executados em containers Docker distintos

### Exemplo de saída:

```
[testes-unitarios] Rodando testes unitários...
[scan-de-seguranca] Procurando vulnerabilidades...
[testes-unitarios] ...
[scan-de-seguranca] ...
```

### Conclusão

Isso demonstra que os jobs foram executados simultaneamente, comprovando o paralelismo.

---

## Tecnologias utilizadas

* Docker
* act
* GitHub Actions
* Ubuntu

---

## Estrutura do projeto

```
.
├── README.md
├── comandos.txt
└── .github/
    └── workflows/
        ├── 01-hello-local.yml
        └── 02-pipeline-principal.yml
```
