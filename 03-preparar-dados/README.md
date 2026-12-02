# 03 — Preparar os dados para exploração

> **Curso original:** Prepare Data for Exploration
> **Plataforma:** Coursera · Google Data Analytics Professional Certificate
> **Concluído em:** 19/10/2026

---

## 📝 Como foi para mim

Aprendi de onde vêm os dados, como avaliar se uma fonte é confiável e quais são os tipos de dados. E escrevi minhas primeiras consultas em SQL no BigQuery. Foi a parte de que mais gostei no curso até agora: ver uma pergunta virar código e o resultado aparecer na hora.

O que me travou foi configurar e entender o BigQuery. No começo eu me perdia entre projeto, conjunto de dados e tabela, e não sabia direito onde clicar. Fui seguindo os exercícios com calma, um passo de cada vez, e depois de repetir algumas vezes entendi a lógica:

projeto → conjunto de dados → tabela

---

## 📦 De onde vêm os dados

| Fonte | Quem coletou | Confiança |
|-------|--------------|-----------|
| **Primeira mão** | Você ou sua empresa | Alta |
| **Segunda mão** | Outra empresa, direto da fonte | Média |
| **Terceira mão** | Alguém que juntou de vários lugares | Precisa conferir |

---

## 🗂️ Tipos de dados

| Grupo | Tipo | Exemplo |
|-------|------|---------|
| Quantitativo | Discreto | Número de clientes no dia |
| Quantitativo | Contínuo | Tempo de espera na fila |
| Qualitativo | Nominal (sem ordem) | Forma de pagamento: Pix, cartão, dinheiro |
| Qualitativo | Ordinal (com ordem) | Avaliação de 1 a 5 estrelas |

- **Estruturados:** linhas e colunas (planilha, banco de dados)
- **Não estruturados:** foto, vídeo, áudio, texto livre

---

## 🚩 Viés nos dados

| Viés | O que é |
|------|---------|
| **Amostragem** | A amostra não representa a população |
| **Observador** | Pessoas diferentes registram a mesma coisa de jeitos diferentes |
| **Interpretação** | Ler a mesma informação de formas diferentes |
| **Confirmação** | Procurar só o que confirma o que eu já achava |

---

## ✅ Fonte boa é ROCCC

| Letra | Pergunta |
|-------|----------|
| **R**eliable (confiável) | Dá para confiar em quem fez? |
| **O**riginal | Consigo chegar na fonte original? |
| **C**omprehensive (completa) | Tem tudo o que preciso? |
| **C**urrent (atual) | Está atualizada? |
| **C**ited (citada) | Outras fontes sérias usam? |

---

## 🔗 Bancos de dados relacionais

- **Chave primária (PK):** identifica cada linha. Única e nunca vazia
- **Chave estrangeira (FK):** aponta para a chave primária de outra tabela

---

## 🗄️ Consultas que fiz no BigQuery

(em breve)
