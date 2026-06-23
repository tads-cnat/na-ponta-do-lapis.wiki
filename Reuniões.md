# Reunião - 23/06/2026
## Entregas E2 (apresentação 30/06):
- [X] Documento Arquitetural (Diagrama de Componentes)
- [X] Implementação de um Padrão de Projeto
- [X] Filtros com Django Filter em pelo menos 2 CDUs 
- [ ] Consultas Avançadas com objetos ORM dos CDUs implementados (4~6 CDUs)
- [ ] Implementação de acesso a API externa
- [ ] Documentação da API (Swagger final)
- [ ] Frontend dos CDUs implementados e integrados (4~6 CDUs - Perfil, Família, Metas, Transação, Conta)
- [ ] Detalhamento dos CDUs implementados (4~6 CDUs) e regras de negócio

## O que fizemos?
- Filtros com Django Filter em pelo menos 2 CDUs (implementado no BE, falta FE)
- Testamos a implmentação no Codespaces
  - npm install && npm run frontend (só na 1° execução - y) && npm run dev (script já lança do BE) / liberar portas do FE e BE (CI valida se FE e BE estão Ok)
- Ver API externa para ler PDF de fatura (Gemini com 100 reqs por dia)

## Dificuldades?

## O que faremos?
- Foco:
  - Criar Gráfico da tela Contas
  - Implementação de acesso a API externa (identificar: cotação de moedas - AwesomeAPI - Parcial, login com Google)
- Finalizar:
  - Implementação de um Padrão de Projeto (Factory - metas)
  - Detalhamento dos CDUs implementados (4~6 CDUs) e regras de negócio (Conta e Transação)
  - Consultas Avançadas com objetos ORM dos CDUs implementados (A fazer: Conta e Metas; 2 feitos - Transações e Família: feito no BE, falta FE)
  - Frontend dos CDUs implementados e integrados (4~6 CDUs - Perfil - 80%, Família - 30%, Metas - 70%, Transação - 90%, Conta - 90%)
  - issues abertas para criação de telas do Front-End (dashboard - 0%, landpage - 100%, perfil,  família)
  - Detalhamento dos CDUs implementados (4~6 CDUs) e regras de negócio (60%)
- Apresentação da E2 (imagens nitidas, sem fundo preto, visíveis; documentos extensos devem ser abreviados); Vídeo para o WTADS

# Reunião - 16/06/2026
## Entregas E2 (apresentação 30/06):
- [X] Documento Arquitetural (Diagrama de Componentes)
- [ ] Consultas Avançadas com objetos ORM dos CDUs implementados (4~6 CDUs)
- [ ] Implementação de um Padrão de Projeto
- [ ] Filtros com Django Filter em pelo menos 2 CDUs 
- [ ] Implementação de acesso a API externa
- [ ] Documentação da API (Swagger final)
- [ ] Frontend dos CDUs implementados e integrados (4~6 CDUs - Perfil, Família, Metas, Transação, Conta)
- [ ] Detalhamento dos CDUs implementados (4~6 CDUs) e regras de negócio

## O que fizemos?
- Documento Arquitetural (Diagrama de Componentes)
- Consultas Avançadas com objetos ORM dos CDUs implementados (4~6 CDUs - Descrição: integração entre dois modelos, dois joins - ex: mostrar transações dos usuários na conta, saque, pagamento; transações fora do padrão - faixa de gastos e ao extrapolar gera alerta)

## Dificuldades?
- Problema no Codespace a ser consertado ao final da implementação

## O que faremos?
- Foco:
  - Criar Gráfico da tela Contas
  - Implementação de acesso a API externa (identificar: cotação de moedas - AwesomeAPI, login com Google)

- Finalizar:
  - Implementação de um Padrão de Projeto (Factory - metas)
  - Detalhamento dos CDUs implementados (4~6 CDUs) e regras de negócio (Conta e Transação)
  - Consultas Avançadas com objetos ORM dos CDUs implementados (A fazer: Conta e Metas; 2 feitos - Transações e Família: feito no BE, falta FE)
  - Filtros com Django Filter em pelo menos 2 CDUs (implementado no BE, falta FE)
  - Frontend dos CDUs implementados e integrados (4~6 CDUs - Perfil - 80%, Família - 30%, Metas - 70%, Transação - 90%, Conta - 90%)
  - issues abertas para criação de telas do Front-End (dashboard - 0%, landpage - 0%, perfil,  família)
  - Detalhamento dos CDUs implementados (4~6 CDUs) e regras de negócio


# Reunião - 09/06/2026
## Entregas E2 (apresentação 30/06):
- [ ] Documento Arquitetural (Diagrama de Componentes)
- [ ] Implementação de um Padrão de Projeto
- [ ] Consultas Avançadas com objetos ORM dos CDUs implementados (4~6 CDUs - dois modelos, dois joins - mostrar transações dos usuários na conta, saque, pagamento; transações fora do padrão - faixa de gastos e ao extrapolar gera alerta)
- [ ] Filtros com Django Filter em pelo menos 2 CDUs 
- [ ] Implementação de acesso a API externa
- [ ] Documentação da API (Swagger final)
- [ ] Frontend dos CDUs implementados e integrados (4~6 CDUs)
- [ ] Detalhamento dos CDUs implementados (4~6 CDUs) e regras de negócio

## O que fizemos?
- issues abertas para criação de telas do Front-End (metas)
- Frontend dos CDUs implementados e integrados (4~6 CDUs): escolher os CDUs para priorizar (Conta e Transação)
- Detalhamento dos CDUs implementados (4~6 CDUs) e regras de negócio (Login, Família)

## Dificuldades?

## O que faremos?
- issues abertas para criação de telas do Front-End (dashboard, perfil, landpage, família)
- Detalhamento dos CDUs implementados (4~6 CDUs) e regras de negócio (Conta e Transação)
- Implementação de acesso a API externa (identificar: cotação de moedas - AwesomeAPI, login com Google)
- Documento Arquitetural (Diagrama de Componentes)
- Implementação de um Padrão de Projeto (Factory - metas)
- Criar Gráfico da tela Contas
- Consultas Avançadas com objetos ORM dos CDUs implementados (4~6 CDUs - Descrição: integração entre dois modelos, dois joins - ex: mostrar transações dos usuários na conta, saque, pagamento; transações fora do padrão - faixa de gastos e ao extrapolar gera alerta)

# Reunião - 02/06/2026
## Entregas E2 (apresentação 30/06):
- [ ] Documento Arquitetural (Diagrama de Componentes)
- [ ] Implementação de um Padrão de Projeto
- [ ] Consultas Avançadas com objetos ORM dos CDUs implementados (4~6 CDUs)
- [ ] Filtros com Django Filter em pelo menos 2 CDUs 
- [ ] Implementação de acesso a API externa
- [ ] Documentação da API
- [ ] Frontend dos CDUs implementados e integrados (4~6 CDUs)
- [ ] Detalhamento dos CDUs implementados (4~6 CDUs) e regras de negócio

## O que fizemos?
- Prototipagem das telas (Modo escuro)
- Conserto de inconsistência no BE de Conta (permitir um banco associado a mais de um cliente)


- Facilitação do preenchimento dos formulários (/gastos - UPLOAD de arquivo para ser enviado a IA, criar prompt padrão e solicitar formato de saída - JSON?; criar parser para ler o JSON e criar dados com base nos endpoints)
- Definir API externa: OpenAI

Site para gerar a chave: https://platform.openai.com/api-keys

```bash
# pip install openai

import os
from openai import OpenAI

# Inicializa o cliente apontando para o servidor do DeepSeek - 5mi de tokens, ChatGPT - $5
client = OpenAI(
    base_url="https://api.deepseek.com",
    api_key="SUA_CHAVE_DE_API_DO_DEEPSEEK" # Pegue no painel da DeepSeek
)

completion = client.chat.completions.create(
    model="deepseek-v4-flash", # Ou utilize o "deepseek-v4-pro"
    messages=[
        {"role": "system", "content": "Você é um assistente prestativo."},
        {"role": "user", "content": "Explique o que é uma API."}
    ]
)

print(completion.choices.message.content)
```

API Awesome: curl https://economia.awesomeapi.com.br/json/last/USD-BRL


## Dificuldades?
-

## O que faremos?
- issues abertas para criação de telas do Front-End (dashboard, metas, perfil, landpage, família)
- Frontend dos CDUs implementados e integrados (4~6 CDUs): escolher os CDUs para priorizar (Login, Família, Conta e Transação)
  - Atualizar documento doc/cdu/cdu.md (legendas)
- Detalhamento dos CDUs implementados (4~6 CDUs) e regras de negócio
- Implementação de acesso a API externa (identificar: cotação de moedas - AwesomeAPI, login com Google)
- Documento Arquitetural (Diagrama de Componentes)
- Implementação de um Padrão de Projeto
- Criar Gráfico da tela Contas



# Reunião - 26/05/2026
## Entregas E2 (apresentação 30/06):
- [ ] Documento Arquitetural (Diagrama de Componentes)
- [ ] Implementação de um Padrão de Projeto
- [ ] Consultas Avançadas com objetos ORM dos CDUs implementados (4~6 CDUs)
- [ ] Filtros com Django Filter em pelo menos 2 CDUs 
- [ ] Implementação de acesso a API externa
- [ ] Documentação da API
- [ ] Frontend dos CDUs implementados e integrados (4~6 CDUs)
- [ ] Detalhamento dos CDUs implementados (4~6 CDUs) e regras de negócio

## O que fizemos?
- Novo gerente: Eduardo
- issues abertas para criação de telas do Front-End (dashboard, metas, perfil, landpage, família)
- Remodelagem dos protótipos (Figma)
- Feedback da apresentação
- Diagramas: feito pacotes; container revisado

## Dificuldades?
-

## O que faremos?
- issues abertas para criação de telas do Front-End (dashboard, metas, perfil, landpage, família)
- Frontend dos CDUs implementados e integrados (4~6 CDUs): escolher os CDUs para priorizar (Login, Família, Conta e Transação)
  - Atualizar documento doc/cdu/cdu.md (legendas)
- Detalhamento dos CDUs implementados (4~6 CDUs) e regras de negócio
- Implementação de acesso a API externa (identificar: cotação de moedas, login com Google)
- Documento Arquitetural (Diagrama de Componentes)
- Implementação de um Padrão de Projeto


# Reunião - 19/05/2026
- Apresentações da E1

# Reunião - 12/05/2026
- Apresentações da E1

# Reunião - 05/05/2026
## Entregas E1 (apresentação 12/05):
- [X] CDU Principal Implementado - Backend
- [X] Documento de Riscos, Glossário
- [X] Detalhamento do CDU Principal (CRUD Transações)
- [X] Diagramas de Contexto, Container
- [X] Modelo Objeto-Relacional (Diagrama de Classe e Modelos django)
- [X] Documentação com swagger (PDF nos docs)
- [ ] CDU Principal Implementado - Frontend (Integrado com o backend)

## O que fizemos?
- Revisar relações da classe Meta (Categoria e TipoMeta)
- Revisar Figma (Cadastro, colocar * nos campos obrigatórios; desenvolver campo termos e políticas; falta Conta, Família, Dashboard e Configurações)

## Dificuldades?

## O que faremos?
- CDU Principal Implementado - Frontend (Integrado com o backend): prioridade (Transações, Contas e Login)
- Mergear na main a funcionalidade de autenticação
- Diagrama de Container (consertar protocolo de ligação ao BD e serviço externo)
- Revisar Doc. Visão: foco em regras de negócio e requisitos funcionais
- Criar apresentação para a E1 (vídeo do sistema em funcionamento e slides)



# Reunião - 28/04/2026
## Entregas E1 (apresentação 12/05):
- [X] CDU Principal Implementado - Backend
- [X] Documento de Riscos, Glossário
- [X] Detalhamento do CDU Principal (CRUD Transações)
- [X] Diagramas de Contexto, Container
- [X] Modelo Objeto-Relacional (Diagrama de Classe e Modelos django)
- [X] Documentação com swagger (PDF nos docs)
- [ ] CDU Principal Implementado - Frontend (Integrado com o backend)

## O que fizemos?
- Ambiente no Codespaces criado e testado durante a reunião; banco Postgre com conexão (BD por usuário)
- BE: ainda sem autenticacao e regras de negocio (focado em BE e Figma)
- FE ainda não sendo implementado (ainda integrado dentro do devcontainer do BE)
- O diagrama apresenta 3 container separados, mas a implementação atual traz BE e FE integrados (angular é iniciado no container do FE)

## Dificuldades?
- Uso no Figma

## O que faremos?
- Diagrama de Container (consertar protocolo de ligação ao BD e serviço externo)
- Revisar relações da classe Meta (Categoria e TipoMeta)
- CDU Principal Implementado - Frontend (Integrado com o backend)
- Revisar Doc. Visão: foco em regras de negócio e requisitos funcionais
- Revisar Figma (Cadastro, colocar * nos campos obrigatórios; desenvolver campo termos e políticas; falta Conta, Família, Dashboard e Configurações)
- Criar apresentação para a E1


# Reunião - 14/04/2026

Entregas E1 (apresentação 12/05):
- [X] CDU Principal Implementado - Backend
- [X] Documento de Riscos, Glossário
- [X] Detalhamento do CDU Principal (CRUD Transações)

- [ ] Diagramas de Contexto, Container
- [ ] Modelo Objeto-Relacional (Diagrama de Classe e Modelos django)
- [ ] Documentação com swagger (PDF nos docs)
- [ ] CDU Principal Implementado - Frontend (Integrado com o backend)

Testamos sistema Codespaces (pendente)
CRUD Entidades

## O que fizemos?
 - Elencar as principais entidades do UC principal (Usuário, Transacao, ContaFinanceira, Meta)
 - Criar CRUD endpoint das entidades (CDU Principal Implementado - Backend)
 - Detalhamento do CDU Principal (CRUD Transações)
 - Modelo Objeto-Relacional (Diagrama de Classe e Modelos django)

## Dificuldades?
## O que faremos?
- Ajustar o Codespaces para executar o projeto ou configurar de acordo com as máquinas do Lab 12 (Bruno)
- Elencar as principais entidades do UC principal (Marcador) - Wagner
- Ajuste de endpoint: transacoes (pede dados que não precisa passar), conta
- Diagramas de Contexto, Container
- Modelo Objeto-Relacional (Diagrama de Classe e Modelos django)


# Reunião - 07/04/2026
## O que fizemos?
- Diagramas 4+1
- Reunião com o cliente
- Pastas das entidades (Usuário, Post)

Em progresso:
- Modelo Objeto Relacional
- Detalhamento dos UC

Na reunião:
- Validação dos diagramas
- Elencar as entidades do UC principal
- Perfis de usuário (Pessoa, Visitante, Usuário, Admin, AdministradorFamilia)
 a) Trabalhar com papeis ('ADMIN', 'USER') e permitir a utilização de certos módulos com base nas permissões
 b) Disponibilizar algumas funcionalidades para o visitante (acesso sem estar logado)

## Dificuldades?
## O que faremos?
 - Elencar as principais entidades do UC principal (Usuário, Transacao, ContaFinanceira, Marcador, Meta)
 - Criar CRUD endpoint das entidades (CDU Principal Implementado - Backend)
 - Detalhamento do CDU Principal (CRUD Transações)
 - Modelo Objeto-Relacional (Diagrama de Classe e Modelos django)

# Reunião - 31/03/2026
Entregas E1 (apresentação 12/05):
- [ ] Diagramas de Contexto, Container
- [ ] Modelo Objeto-Relacional(Diagrama de Classe e Modelos django)
- [X] Documento de Riscos, Glossário
- [ ] Detalhamento do CDU Principal (CRUD Transações)
- [ ] Documentação com swagger (PDF nos docs)
- [ ] CDU Principal Implementado - Frontend (Integrado com o backend)
- [ ] CDU Principal Implementado - Backend

Entregas E2:
A verificar com professores das disciplinas:
- [ ] Documento Arquitetural (Diagrama de Componentes): Em andamento
- [ ] Implementação de um Padrão de Projeto: Em andamento
- [ ] Consultas Avançadas com objetos ORM dos CDUs implementados: Ok
- [ ] Implementação de acesso a API externa: Ok (Via CEP)
- [ ] Frontend dos CDUs implementados e integrados: Ok
- [ ] Detalhamento dos CDUs implementados (4~6 CDUs) e regras de negócio: Ok
- [ ] Filtros com Django Filter em pelo menos 2 CDUs
- [ ] Documentação da API

Resumo: 
Dicas: 
- Atribuir um papel de gerente (tarefas: cuidar do repositório, abrir e delegar issues, ajustar o Quadro Kanban; o restante divide tarefas de BE e FE)
- Issues: gerenciadas pelo gerente 
- Utilizar o Codespace (apresentar o sistema semanalmente; criar devcontainer)
- Reuniões extras de progresso e evitar conflitos (aplicativos diferentes)
- Programação em pares: um faz e outro revisa
- Cada aluno ter commits semânticos (não apenas documentação, implementação)

## O que fizemos?
- Documentação: Visão, Glossário, Riscos, UC por prioridade; Diagrama de Deploy
## Dificuldades?
- 
## O que faremos?
- Encaminhamentos (issues)
 - Detalhamento do CDU Principal (CRUD Transações)
 - Modelo Objeto-Relacional(Diagrama de Classe e Modelos django)

