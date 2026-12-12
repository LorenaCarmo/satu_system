# Satú Backend

API de gestão para uma marca artesanal de velas aromáticas e home sprays: controle de insumos, compras, estoque, produção, vendas e margem real por produto.

> 🚧 **Status: em planejamento.** O projeto está na fase de levantamento de requisitos e modelagem. Ainda não há código de aplicação, e este README vai evoluir junto com o projeto.

## Por que este projeto existe

A Satú é uma marca real, de velas e home sprays artesanais. Hoje, insumos e vendas são controlados em uma planilha simples, o que dificulta responder perguntas básicas do negócio:

- Quanto custa de verdade produzir cada produto, considerando preço **e frete** dos insumos?
- Qual a margem por produto?
- Qual fornecedor ficou mais barato ao longo do tempo?
- Quais produtos mais vendem, e para quais clientes?
- O que está acabando no estoque?

O objetivo é substituir a planilha por um backend que responda a essas perguntas com dados confiáveis. Este também é o meu projeto principal de portfólio como desenvolvedora backend, e serve como espaço de prática com Python, FastAPI e PostgreSQL.

## satu_system | Escopo V1

**Dentro do escopo**

- Cadastros: clientes, produtos, insumos e fornecedores
- Compras: compra de insumos com histórico de preço por fornecedor
- Estoque: insumos e produtos prontos
- Produção: com baixa dos insumos no start da fabricação
- Vendas: com devoluções e quebras de produto
- Custo real e margem por produto
- Indicadores: produtos mais vendidos, entre outros
- Alerta de estoque baixo

**Atualização de versão (satu_system | Escopo V2)**

- Adição de Chat de IA para atendimento de clientes: será um projeto separado, que vai consumir os dados deste sistema.
- Adição de módulo com apoio à campanhas sazonais: Dia das Mães, Natal, etc.


## Stack

| Camada:               | Tecnologia:               |
| Linguagem             | Python                    |
| API                   | FastAPI                   |
| Banco de dados        | PostgreSQL                |
| ORM e migrações       | SQLAlchemy 2 + Alembic    |
| Testes                | pytest                    |
| Lint e formatação     | ruff                      |
| Containers            | Docker                    |
| CI                    | GitHub Actions            |

## Roadmap

Cada marco será detalhado aqui conforme for planejado.

- [ ] Documento de visão do produto
- [ ] Requisitos (funcionais, não funcionais e regras de negócio)
- [ ] Modelagem de dados
- [ ] Registros de decisão de arquitetura (ADRs)
- [ ] Fundação (setup do projeto, Docker, CI)

## Documentação

A documentação ficará na pasta `docs/` (visão do produto, requisitos, modelagem e ADRs) e será linkada aqui à medida que for publicada.

## Como rodar

Instruções de instalação e execução serão adicionados em breve.

## Autora

**Lorena Carmo**: tecnóloga em Processos Gerenciais, graduanda em Ciência da Computação e empreendedora, em transição de carreira para TI com foco em desenvolvimento backend e IA aplicada.