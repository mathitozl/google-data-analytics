# 05 — Analisar dados para responder perguntas

> **Curso original:** Analyze Data to Answer Questions
> **Plataforma:** Coursera · Google Data Analytics Professional Certificate
> **Status:** ✅ concluído

---

## 📝 Como foi para mim

Aqui aprendi a juntar tabelas com JOIN, agrupar resultados com GROUP BY e buscar informação de uma tabela na outra com VLOOKUP na planilha. Foi quando a análise começou a parecer análise de verdade, e não só organizar dados.

O que mais me travou foi o VLOOKUP e as subconsultas. No VLOOKUP eu me confundia com a ordem dos argumentos, e na subconsulta demorei para entender uma consulta rodando dentro da outra. Quando travo, faço sempre a mesma coisa: reassisto o vídeo e leio o material de novo, com calma, até fazer sentido.

E continuo gostando muito do BigQuery. Escrever uma consulta e ver o resultado aparecer na hora é a parte do curso que eu mais curto.

---

## 🔄 As 4 fases da análise

| Fase | O que fazer |
|------|-------------|
| **Organizar** | Juntar os dados num lugar só, ordenar e filtrar |
| **Formatar e ajustar** | Deixar legível: tipos certos, colunas certas |
| **Buscar contexto** | Conversar com quem conhece o assunto |
| **Transformar** | Calcular, agrupar e encontrar padrões |

---

## 🔗 Juntando tabelas: JOIN

| JOIN | Traz |
|------|------|
| `INNER JOIN` | Só o que existe nas duas tabelas |
| `LEFT JOIN` | Tudo da esquerda + o que bater da direita |
| `RIGHT JOIN` | Tudo da direita + o que bater da esquerda |
| `FULL OUTER JOIN` | Tudo das duas tabelas |

---

## ➕ Agregação

| Função | Faz |
|--------|-----|
| `COUNT` | Conta linhas |
| `COUNT(DISTINCT)` | Conta valores diferentes |
| `SUM` | Soma |
| `AVG` | Média |
| `MIN` / `MAX` | Menor e maior |
| `GROUP BY` | Agrupa os resultados |
| `HAVING` | Filtra depois de agrupar |

> ⚠️ `WHERE` filtra **antes** de agrupar. `HAVING` filtra **depois**.

---

## 🧩 Subconsultas e tabelas temporárias

- **Subconsulta:** uma consulta dentro da outra
- **Tabela temporária (`WITH`):** quebrar uma análise grande em partes menores

---

## 📗 Planilhas na análise

| Função | Uso |
|--------|-----|
| `VLOOKUP` | Trazer informação de outra tabela |
| `COUNTIF` / `SUMIF` | Contar ou somar com condição |
| `SUMPRODUCT` | Multiplicar colunas e somar |
| **Tabela dinâmica** | Resumir e agrupar sem fórmula |

---

## 🗄️ Consultas que fiz no BigQuery

Base usada: `bigquery-public-data.usa_names.usa_1910_current` (pública e gratuita)

**Contar linhas (COUNT)**
```sql
SELECT COUNT(*) AS linhas
FROM `bigquery-public-data.usa_names.usa_1910_current`
WHERE year = 2020;
```

**Somar (SUM)**
```sql
SELECT SUM(number) AS total
FROM `bigquery-public-data.usa_names.usa_1910_current`
WHERE name = 'Matthew';
```

**Média (AVG)**
```sql
SELECT AVG(number) AS media
FROM `bigquery-public-data.usa_names.usa_1910_current`
WHERE year = 2020;
```

**Menor e maior (MIN e MAX)**
```sql
SELECT MIN(year) AS primeiro_ano, MAX(year) AS ultimo_ano
FROM `bigquery-public-data.usa_names.usa_1910_current`;
```

**Agrupar e ordenar (GROUP BY + ORDER BY)**
```sql
SELECT name, SUM(number) AS total
FROM `bigquery-public-data.usa_names.usa_1910_current`
GROUP BY name
ORDER BY total DESC
LIMIT 10;
```

**Filtrar depois de agrupar (HAVING)**
```sql
SELECT name, SUM(number) AS total
FROM `bigquery-public-data.usa_names.usa_1910_current`
GROUP BY name
HAVING SUM(number) > 1000000;
```

**Consulta dentro de consulta (subconsulta)**
```sql
SELECT name, number
FROM `bigquery-public-data.usa_names.usa_1910_current`
WHERE year = 2020
  AND number > (
    SELECT AVG(number)
    FROM `bigquery-public-data.usa_names.usa_1910_current`
    WHERE year = 2020
  )
LIMIT 10;
```

**Juntar tabelas (WITH + JOIN): nomes de 1990 que ainda aparecem em 2020**
```sql
WITH n1990 AS (
  SELECT DISTINCT name
  FROM `bigquery-public-data.usa_names.usa_1910_current`
  WHERE year = 1990
),
n2020 AS (
  SELECT DISTINCT name
  FROM `bigquery-public-data.usa_names.usa_1910_current`

