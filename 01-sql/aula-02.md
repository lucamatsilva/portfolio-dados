# Aula 2 — SQL: filtrar melhor (AND, inativos e LIKE)

**Data:** 11/12/2026 · **Ambiente:** sqltest.online · **Base:** Sakila (locadora), tabela `customer`

## Perguntas respondidas

| Pergunta | Resultado |
|---|---|
| Clientes ativos da loja 1 (primeiros 10) | MARY SMITH, PATRICIA JOHNSON, LINDA WILLIAMS, ELIZABETH BROWN, MARIA MILLER, DOROTHY TAYLOR, NANCY THOMAS, HELEN HARRIS, DONNA THOMPSON, RUTH MARTINEZ |
| Quantos clientes estão inativos? | **15** de 599 (`active = 0`) |
| Sobrenomes que começam com S (primeiros 10) | SALISBURY, SANBORN, SANCHEZ, SANDERS, SATTERFIELD, SAUER, SCARBOROUGH, SCHILLING, SCHMIDT, SCHOFIELD |

## Consultas que escrevi

```sql
SELECT first_name, last_name FROM customer
WHERE store_id = 1 AND active LIMIT 10;

SELECT COUNT(*) FROM customer WHERE active = 0;

SELECT first_name, last_name FROM customer
WHERE last_name LIKE 'S%' LIMIT 10;
```

## Resumo das funções (meu glossário)

- `SHOW TABLES` = listar tabelas
- `DESCRIBE` = ver colunas da tabela
- `SELECT` = escolher colunas
- `DISTINCT` = valores sem repetir
- `FROM` = qual tabela
- `WHERE` = filtro de linhas
- `AND` = dois filtros juntos
- `LIKE 'S%'` = padrão do filtro, começa com S (`%` é o curinga)
- `COUNT(*)` = contar linhas
- `ORDER BY` = ordenar
- `DESC` = ordem inversa
- `LIMIT` = cortar quantidade

## Aprendizado

A ordem da consulta importa: `WHERE` → coluna → `LIKE` → padrão entre aspas simples. E inativo não é `NULL`, é `active = 0` — conferir como o dado é representado antes de filtrar.
