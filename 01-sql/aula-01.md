# Aula 1 — SQL: explorar, filtrar, contar e ordenar

**Data:** 11/12/2026 · **Ambiente:** sqltest.online · **Base:** Sakila (locadora), tabela `customer`

## Perguntas respondidas

| Pergunta | Resultado |
|---|---|
| Quantos clientes a locadora tem? | **599** (`COUNT(*)`) |
| Quantos são da loja 1? | **326** — logo, 273 são da loja 2 |
| Quais lojas existem? | 1 e 2 (`DISTINCT store_id`) |
| Primeiros 10 sobrenomes em ordem alfabética | ABNEY, ADAM, ALEXANDER, ALLARD, ANDREW, ARCE, ARCHULETA, ARMSTRONG, ARNOLD, ARSENAULT |
| Últimos 10 sobrenomes da loja 1 (ordem inversa) | YOUNG, YANEZ, WYMAN, WOODS, WOOD, WOFFORD, WILLIS, WILLIAMSON, WILLIAMS, WHEELER |

## O que pratiquei

- `SHOW TABLES` (23 tabelas) e `DESCRIBE customer` para conhecer a estrutura antes de consultar
- `SELECT` com colunas específicas em vez de `SELECT *`
- `WHERE` para filtrar por loja
- `COUNT(*)` para contar linhas
- `ORDER BY last_name` + `LIMIT 10` para listar em ordem alfabética, e `DESC` para inverter

## Aprendizado

Descobrir os valores que existem (`DISTINCT`) antes de filtrar evita consulta vazia: filtrar um departamento inexistente retorna zero linhas, e isso também é informação.
