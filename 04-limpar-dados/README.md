# 04 — Limpar e processar os dados

> **Curso original:** Process Data from Dirty to Clean
> **Plataforma:** Coursera · Google Data Analytics Professional Certificate
> **Concluído em:** 17/11/2026

---

## 📝 Como foi para mim

Aprendi que antes de analisar qualquer coisa, os dados precisam ser limpos. Linha repetida, espaço sobrando e informação faltando são mais comuns do que eu imaginava. Também aprendi a usar funções na planilha para encontrar e corrigir esses problemas.

O que me travou foi a sintaxe das funções. Eu entendia o que queria fazer, mas errava na hora de escrever a fórmula: parênteses, vírgula, ordem das coisas. Refiz os exercícios até acertar, e na repetição a estrutura das fórmulas foi ficando natural.

---

## 🧹 Tipos de dado sujo

| Tipo | Exemplo |
|------|---------|
| **Duplicado** | O mesmo cliente cadastrado duas vezes |
| **Desatualizado** | Telefone antigo |
| **Incompleto** | Campo de cidade em branco |
| **Incorreto** | Idade 250 |
| **Inconsistente** | "SP", "São Paulo" e "sao paulo" na mesma coluna |

---

## 📏 Amostra

| Termo | O que é |
|-------|---------|
| **População** | Todo mundo que interessa |
| **Amostra** | A parte que eu realmente estudo |
| **Margem de erro** | Quanto o resultado pode variar em relação à população |
| **Nível de confiança** | Quão seguro estou do resultado (o comum é 95%) |

---

## 📗 Limpando na planilha

| Função | Para quê | Exemplo |
|--------|----------|---------|
| `TRIM` | Tirar espaços sobrando | `=TRIM(A2)` |
| `LEN` | Contar caracteres | `=LEN(A2)` |
| `LEFT` / `RIGHT` / `MID` | Pegar um pedaço do texto | `=LEFT(A2; 2)` |
| `SPLIT` | Separar texto em colunas | `=SPLIT(A2; " ")` |
| `CONCATENATE` | Juntar textos | `=CONCATENATE(A2; " "; B2)` |
| `COUNTIF` | Contar com condição | `=COUNTIF(A:A; A2)` |
| `VLOOKUP` | Buscar em outra tabela | `=VLOOKUP(A2; B:C; 2; FALSE)` |

Também usei **Remover duplicatas** e **Formatação condicional** para encontrar os problemas.

---

## 🗄️ Limpando em SQL

| Comando | Para quê |
|---------|----------|
| `DISTINCT` | Tirar linhas repetidas |
| `TRIM` | Tirar espaços |
| `LENGTH` | Contar caracteres |
| `SUBSTR` | Pegar um pedaço do texto |
| `CAST` | Mudar o tipo do dado |
| `COALESCE` | Trocar valor vazio por outro |

---

## ✔️ Documentar

Tudo o que muda nos dados fica registrado num **changelog**: o que foi feito, quando e por quê. Assim qualquer pessoa (inclusive eu daqui a um mês) entende o que aconteceu.

---

## 🗄️ Consultas que fiz no BigQuery

**Tirar repetidos (DISTINCT)**
```sql
SELECT DISTINCT name
FROM `bigquery-public-data.usa_names.usa_1910_current`
LIMIT 10;
```

**Contar letras do nome (LENGTH)**
```sql
SELECT name, LENGTH(name) AS tamanho
FROM `bigquery-public-data.usa_names.usa_1910_current`
LIMIT 10;
```

**Tirar espaços sobrando (TRIM)**
```sql
SELECT TRIM('   São Paulo   ') AS nome_limpo;
```

