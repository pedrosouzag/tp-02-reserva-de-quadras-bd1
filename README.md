# TP02 – Projeto Completo de um Banco de Dados

Universidade Federal de Ouro Preto (UFOP)  
Instituto de Ciências Exatas e Biológicas (ICEB)  
Departamento de Computação (DECOM)

Disciplina: BCC321 – Banco de Dados I  
Professor: Guilherme Tavares de Assis  
Período: 2026/2

## Integrantes

- Pedro Souza
- Luiz Felipe Bento
- Gabriel Canuto
- David Cristian
- Marcus Leandro
- Pedro Henrique Boseja

## 1. Sobre o projeto

Este trabalho consiste no desenvolvimento de um banco de dados completo para um Sistema de Alocação de Quadras e Espaços Esportivos da UFOP, dando continuidade ao Trabalho Prático I (TP01), no qual foi desenvolvida a modelagem conceitual por meio de um esquema Entidade-Relacionamento Estendido (ERE).

O sistema tem como objetivo gerenciar os espaços esportivos dos campi da Universidade Federal de Ouro Preto, permitindo o controle de usuários, organizações, modalidades esportivas, horários de funcionamento, agendamentos, participantes, bloqueios e chamados de suporte.

## 2. Objetivos

O TP02 tem como objetivo revisar a modelagem desenvolvida no trabalho anterior, realizar seu mapeamento para o modelo relacional, implementar fisicamente o banco de dados e desenvolver uma versão inicial do sistema para interação com os dados armazenados.

O projeto contempla a documentação dos requisitos, a elaboração dos esquemas ERE e relacional, a implementação das tabelas e restrições de integridade, a inserção de dados e o desenvolvimento de uma aplicação com, no mínimo, quatro consultas e duas operações de atualização (UPDATE e/ou DELETE).

## 3. Organização do repositório

```text
TP02/
├── docs/
├── database/
├── src/
└── README.md
```

## 4. Tecnologias utilizadas

- PostgreSQL 19 – sistema gerenciador de banco de dados utilizado para a implantação do banco.
- pgAdmin 4 – interface gráfica para administração do banco e execução dos scripts SQL.
- SQL – criação das tabelas, restrições de integridade e inserção dos dados (pasta `database/`).

- Python 3 – linguagem do sistema, um menu no terminal (pasta `src/`).
- psycopg2 – biblioteca que conecta o Python ao PostgreSQL.

## 5. Execução

### 5.1. O que precisa ter instalado

- PostgreSQL, rodando em `localhost` na porta 5432
- Python 3
- Git

### 5.2. Baixar o projeto

```powershell
git clone https://github.com/pedrosouzag/tp-02-reserva-de-quadras-bd1.git
cd tp-02-reserva-de-quadras-bd1
```

### 5.3. Criar o banco

O banco precisa se chamar `alocacao_quadras`, e os scripts devem ser executados nesta ordem: primeiro as tabelas, depois os dados.

**Pelo pgAdmin:**

1. Em *Databases*, clique com o botão direito, vá em *Create > Database* e dê o nome `alocacao_quadras`.
2. Selecione o banco criado e abra o *Query Tool*.
3. Abra e execute `database/01_criacao_tabelas.sql`.
4. Abra e execute `database/02_insercao_dados.sql`.

**Ou pelo terminal, com o `psql`:**

```powershell
psql -h localhost -U postgres -c "CREATE DATABASE alocacao_quadras;"
psql -h localhost -U postgres -d alocacao_quadras -f database/01_criacao_tabelas.sql
psql -h localhost -U postgres -d alocacao_quadras -f database/02_insercao_dados.sql
```

### 5.4. Instalar a dependência do Python

```powershell
pip install -r requirements.txt
```

### 5.5. Executar o sistema

```powershell
python src/main.py
```

O programa pede a senha do usuário `postgres` e abre o menu. Se o seu PostgreSQL usa outro usuário, porta ou nome de banco, altere os valores no início de `src/conexao.py`.

### 5.6. O que testar

| Opção | Operação | Exemplo com os dados inseridos |
|---|---|---|
| 1 | Horários livres de um espaço em uma data | espaço `1`, data `2026-11-24` |
| 2 | Agendamentos de um aluno | CPF `06973133525` |
| 3 | Espaços por modalidade | `futsal` |
| 4 | Histórico de matrículas de um aluno | CPF `06973133525` |
| 5 | Mudar a situação de um espaço (UPDATE) | espaço `1`, situação `manutencao` |
| 6 | Remover um agendamento (DELETE) | agendamento `1`, confirmando com `s` |

Exemplo da opção 1:

```text
Horarios livres:
  Ginasio Poliesportivo - 24/11/2026 - 10:00 as 11:00
  Ginasio Poliesportivo - 24/11/2026 - 11:00 as 12:00
```

Ao remover um agendamento, os blocos de horário dele voltam a ficar livres. Para voltar aos dados iniciais, apague o banco e repita o passo 5.3.

---

BCC321 – Banco de Dados I | UFOP | 2026/2
