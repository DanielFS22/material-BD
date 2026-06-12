# material-BD
BD estudo

**# 🗄️ GUIA DE ESTUDOS VISUAL — SQL SERVER
### Designer Instrucional de Elite | Neurociência Aplicada ao Aprendizado

---

# 🏛️ MÓDULO 1 — ARQUITETURA INVISÍVEL E MODELAGEM

---

## 🔄 O CICLO DE VIDA DOS DADOS

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     LINHA DO TEMPO DE UM BANCO DE DADOS                  │
└─────────────────────────────────────────────────────────────────────────┘

   [1]                [2]                [3]                [4]
MINI-MUNDO    ──►   DER / CONCEITUAL  ──►  ESQUEMA RELACIONAL  ──►  PROJETO FÍSICO
                                                                        (SQL)

  📝 Texto        🟦 Diagrama           📋 Tabelas             🖥️ CREATE TABLE
  Descrição       Entidade-             no papel               no servidor
  do negócio      Relacionamento        (papel + chaves)       real
```

| Fase | Nome Técnico | O que é? | Produto Final |
|------|-------------|----------|---------------|
| 1️⃣ | Modelo Descritivo | Texto livre descrevendo o negócio | "Mini-mundo" |
| 2️⃣ | Modelo Conceitual | Desenho das entidades e ligações | Diagrama DER |
| 3️⃣ | Modelo Lógico | Estrutura das tabelas e chaves | Esquema Relacional |
| 4️⃣ | Projeto Físico | Código SQL real no banco | Scripts DDL |

---

## 🟦 ELEMENTOS DO DER

### 🎯 ENTIDADES

```
╔══════════════════════════════════════════════════╗
║  ENTIDADE FORTE              ENTIDADE FRACA       ║
║  ┌──────────────┐            ╔══════════════╗     ║
║  │   CLIENTE    │            ║  DEPENDENTE  ║     ║
║  └──────────────┘            ╚══════════════╝     ║
║                                                   ║
║  Existe por si só            Depende de outra     ║
║  Tem PK própria              entidade para        ║
║  Retângulo simples           existir              ║
║                              Retângulo duplo      ║
╚══════════════════════════════════════════════════╝
```

### 🎯 ATRIBUTOS

| Tipo | Símbolo no DER | Exemplo | O que significa? |
|------|---------------|---------|-----------------|
| **Simples** | Oval simples | CPF, Nome | Valor único, indivisível |
| **Composto** | Oval com sub-ovals | Endereço → Rua + Nº + CEP | Pode ser dividido em partes |
| **Multivalorado** | Oval duplo | Telefone(s) | Pode ter vários valores |
| **Derivado** | Oval tracejado | Idade (vem de DataNasc) | Calculado a partir de outro |
| **Identificador (PK)** | Oval sublinhado | CPF, CodCliente | Identifica unicamente a entidade |

### 🎯 RELACIONAMENTOS

```
┌────────────┐         ┌─────────────────┐         ┌────────────┐
│  CLIENTE   │─────────│    REALIZA       │─────────│   PEDIDO   │
└────────────┘         └─────────────────┘         └────────────┘
                       (losango = relacionamento)
```

---

## 📐 CARDINALIDADE E PARTICIPAÇÃO

### Tabela de Cardinalidades

| Tipo | Notação | Regra | Exemplo |
|------|---------|-------|---------|
| **1 : 1** | `───── ─────` | Um para um | Pessoa ↔ CNH |
| **1 : N** | `───── ═════` | Um para muitos | Cliente → Pedidos |
| **M : N** | `═════ ═════` | Muitos para muitos | Alunos ↔ Disciplinas |

### Participação: Total vs Parcial

```
PARTICIPAÇÃO TOTAL (obrigatória)      PARTICIPAÇÃO PARCIAL (opcional)
Linha DUPLA ══════                     Linha SIMPLES ──────

Todo funcionário DEVE ter              Um cliente PODE ter
um departamento                        zero ou mais pedidos
```

### 🎯 Notação Minimax (min, max)

```
Notação: (min, max)  →  lê-se: "no mínimo X e no máximo Y"

Exemplos:
(0, 1)  = Participação Parcial, máximo 1      → opcional, único
(1, 1)  = Participação Total, máximo 1        → obrigatório, único
(0, N)  = Participação Parcial, muitos        → opcional, vários
(1, N)  = Participação Total, muitos          → obrigatório, vários
```

---

## 🗺️ MAPEAMENTO → ESQUEMA RELACIONAL

### Regras de Ouro: Do DER para a Tabela

```
┌─────────────────────────────────────────────────────┐
│  DER                    ESQUEMA RELACIONAL           │
├─────────────────────────────────────────────────────┤
│  Entidade           →   Relação (Tabela)             │
│  Atributo           →   Coluna (Atributo)            │
│  Instância          →   Tupla (Linha/Registro)       │
└─────────────────────────────────────────────────────┘
```

### Chaves: PK e FK

| Tipo | Sigla | Regra |
|------|-------|-------|
| **Chave Primária Simples** | PK | Uma única coluna identifica o registro |
| **Chave Primária Composta** | PK | Duas ou mais colunas juntas identificam |
| **Chave Estrangeira** | FK | Coluna que referencia a PK de outra tabela |

### ⚠️ Regras Especiais de Mapeamento

```
┌─────────────────────────────────────────────────────────────────┐
│  RELACIONAMENTO M:N  →  VIRA UMA NOVA TABELA (tabela associativa)│
│                                                                   │
│  Alunos ↔ Disciplinas  →  Tabela: Matriculas(AlunoID, DisciplID) │
├─────────────────────────────────────────────────────────────────┤
│  ATRIBUTO MULTIVALORADO  →  VIRA UMA NOVA TABELA                 │
│                                                                   │
│  Telefone(s) do Cliente →  Tabela: Telefones(ClienteID, Numero)  │
└─────────────────────────────────────────────────────────────────┘
```

---

## ⚗️ PROPRIEDADES ACID DAS TRANSAÇÕES

```
╔═══════════╦═══════════════════════════════════════════════════════════╗
║ PROPRIEDADE║ O QUE GARANTE?                                            ║
╠═══════════╬═══════════════════════════════════════════════════════════╣
║    A       ║  ATOMICIDADE                                              ║
║  💣 Tudo   ║  A transação é "tudo ou nada".                           ║
║  ou Nada   ║  Se falhar no meio → ROLLBACK total.                     ║
║            ║  Ex: Transferência bancária — debita E credita, ou nada. ║
╠═══════════╬═══════════════════════════════════════════════════════════╣
║    C       ║  CONSISTÊNCIA                                             ║
║  ✅ Regras ║  O banco vai de um estado válido para outro válido.       ║
║  sempre OK ║  Nunca viola as regras de negócio ou constraints.        ║
╠═══════════╬═══════════════════════════════════════════════════════════╣
║    I       ║  ISOLAMENTO                                               ║
║  🔒 Sem    ║  Transações simultâneas não se "veem" mutuamente.        ║
║  Espionagem║  Cada uma opera como se fosse a única no banco.          ║
╠═══════════╬═══════════════════════════════════════════════════════════╣
║    D       ║  DURABILIDADE                                             ║
║  💾 Para   ║  Após o COMMIT, os dados persistem.                      ║
║  sempre    ║  Mesmo com falha de energia ou crash do servidor.        ║
╚═══════════╩═══════════════════════════════════════════════════════════╝
```

---
---

# 💬 MÓDULO 2 — A LINGUAGEM SQL E FILTROS

---

## 🗂️ MAPA DAS SUBLINGUAGENS SQL

```
╔════════════════════════════════════════════════════════════════════╗
║                        SQL SERVER                                  ║
╠══════════════╦══════════════════╦════════════════════════════════╗ ║
║    DDL       ║      DML         ║           DCL                  ║ ║
║  (Estrutura) ║   (Dados)        ║   (Controle de Acesso)         ║ ║
╠══════════════╬══════════════════╬════════════════════════════════╣ ║
║ CREATE       ║ SELECT           ║ GRANT  → dá permissão          ║ ║
║ ALTER        ║ INSERT           ║ REVOKE → remove permissão      ║ ║
║ DROP         ║ UPDATE           ║ DENY   → bloqueia explicamente ║ ║
║ TRUNCATE     ║ DELETE           ║                                ║ ║
╠══════════════╬══════════════════╬════════════════════════════════╣ ║
║ Cria/altera  ║ Manipula os      ║ Controla quem pode             ║ ║
║ estruturas   ║ registros        ║ fazer o quê                    ║ ║
╚══════════════╩══════════════════╩════════════════════════════════╝ ║
╚════════════════════════════════════════════════════════════════════╝
```

### ⚠️ TRUNCATE vs DELETE

| | TRUNCATE | DELETE |
|-|---------|--------|
| **Remove tudo?** | Sim, todos os registros | Sim (sem WHERE) |
| **Pode usar WHERE?** | ❌ Não | ✅ Sim |
| **Velocidade** | ⚡ Muito rápido | 🐢 Mais lento |
| **Rollback** | Depende (DDL) | ✅ Sim (DML) |
| **Reset IDENTITY** | ✅ Sim | ❌ Não |

---

## 🛠️ O COMANDO SELECT — ESTRUTURA VISUAL

```sql
-- ESQUELETO COMPLETO DO SELECT (ordem obrigatória!)
SELECT   [DISTINCT] coluna1, coluna2 AS apelido    -- O que trazer
FROM     tabela                                    -- De onde
WHERE    condição                                  -- Filtro de linhas
GROUP BY coluna                                    -- Agrupamento
HAVING   condição_de_grupo                         -- Filtro de grupos
ORDER BY coluna [ASC | DESC];                      -- Ordenação
```

### ALIAS (Apelidos)

```sql
-- Apelido de coluna (AS é opcional, mas use sempre por clareza)
SELECT Nome AS 'Nome do Cliente', Salario * 1.1 AS 'Salário Reajustado'
FROM Funcionarios;

-- Apelido de tabela (abreviação)
SELECT c.Nome, p.DataPedido
FROM Clientes AS c
JOIN Pedidos AS p ON c.ClienteID = p.ClienteID;
```

### DISTINCT e ORDER BY

```sql
-- DISTINCT: remove duplicatas
SELECT DISTINCT Cidade FROM Clientes;

-- ORDER BY: ASC (padrão, crescente) | DESC (decrescente)
SELECT Nome, Salario
FROM Funcionarios
ORDER BY Salario DESC, Nome ASC;  -- ordena por 2 critérios
```

---

## 🔍 FILTROS AVANÇADOS: WHERE E LIKE

### Guia Visual de Caracteres Coringas

```
╔════════════╦══════════════════════════════╦═══════════════════════════╗
║  CORINGA   ║ SIGNIFICA                    ║ EXEMPLO PRÁTICO           ║
╠════════════╬══════════════════════════════╬═══════════════════════════╣
║     %      ║ Qualquer sequência           ║ 'A%'    → começa com A    ║
║            ║ de 0 ou mais caracteres      ║ '%Silva' → termina Silva  ║
║            ║                              ║ '%ar%'  → contém 'ar'     ║
╠════════════╬══════════════════════════════╬═══════════════════════════╣
║     _      ║ Exatamente 1 caractere       ║ '_ato'  → Gato, Pato, Rato║
║            ║ qualquer                     ║ 'M_ria' → Maria, Márcia   ║
╠════════════╬══════════════════════════════╬═══════════════════════════╣
║    [ ]     ║ Qualquer 1 caractere         ║ '[AEI]%' → começa A, E, I ║
║            ║ da lista informada           ║ '[A-F]%' → começa A até F ║
╠════════════╬══════════════════════════════╬═══════════════════════════╣
║    [^ ]    ║ Qualquer 1 caractere         ║ '[^AEI]%' → NÃO começa    ║
║            ║ que NÃO esteja na lista      ║ com vogal                 ║
╚════════════╩══════════════════════════════╩═══════════════════════════╝
```

```sql
-- Exemplos práticos de LIKE
SELECT * FROM Clientes WHERE Nome LIKE 'A%';         -- começa com A
SELECT * FROM Clientes WHERE Nome LIKE '%Silva%';    -- contém Silva
SELECT * FROM Clientes WHERE CPF LIKE '___.___.___-__'; -- máscara
SELECT * FROM Clientes WHERE Telefone LIKE '[0-9]%'; -- começa com número
```

### ⚠️ CUIDADO COM NULL! — Pegadinha Clássica

```
┌────────────────────────────────────────────────────────┐
│  ❌ ERRADO:  WHERE Email = NULL     (NUNCA funciona!)   │
│  ❌ ERRADO:  WHERE Email <> NULL    (NUNCA funciona!)   │
│                                                        │
│  ✅ CERTO:   WHERE Email IS NULL                       │
│  ✅ CERTO:   WHERE Email IS NOT NULL                   │
└────────────────────────────────────────────────────────┘
```

💡 **Por quê?** NULL não é um valor — é a **ausência** de valor.
Comparar algo com "nada" usando `=` sempre retorna UNKNOWN (não TRUE, não FALSE).

---
---

# 🔗 MÓDULO 3 — JUNÇÕES E MANIPULAÇÃO AVANÇADA

---

## 🌐 O UNIVERSO DOS JOINs

### Diagrama Visual de Conjuntos

```
    TABELA A             TABELA B
   ╔═════════╗          ╔═════════╗
   ║    A    ║          ║    B    ║
   ║  ┌──────╬────────┐ ║         ║
   ║  │      ║  INNER ║ ║         ║
   ║  │  A   ║  JOIN  │ ║    B    ║
   ║  │ only ║        │ ║  only   ║
   ║  └──────╬────────┘ ║         ║
   ╚═════════╝          ╚═════════╝
```

### Tabela Comparativa de JOINs

| JOIN | O que retorna | Analogia |
|------|--------------|---------|
| **INNER JOIN** | Apenas o que existe nos DOIS lados | Interseção dos conjuntos |
| **LEFT JOIN** | Tudo da esquerda + correspondências da direita | A completo + interseção |
| **RIGHT JOIN** | Tudo da direita + correspondências da esquerda | B completo + interseção |
| **FULL JOIN** | Tudo de ambos, com NULLs onde não há correspondência | União total |
| **CROSS JOIN** | Produto cartesiano (toda linha com toda linha) | Todas as combinações possíveis |

### 🛠️ Sintaxe Visual

```sql
-- INNER JOIN: apenas matches
SELECT c.Nome, p.DataPedido
FROM Clientes c
INNER JOIN Pedidos p ON c.ClienteID = p.ClienteID;

-- LEFT JOIN: todos os clientes (mesmo sem pedido)
SELECT c.Nome, p.DataPedido
FROM Clientes c
LEFT JOIN Pedidos p ON c.ClienteID = p.ClienteID;

-- FULL JOIN: todos de ambos os lados
SELECT c.Nome, p.DataPedido
FROM Clientes c
FULL JOIN Pedidos p ON c.ClienteID = p.ClienteID;

-- CROSS JOIN: todas as combinações (cuidado: explosão de linhas!)
SELECT c.Nome, p.Produto
FROM Clientes c
CROSS JOIN Produtos p;
```

### 💡 Filtrar APENAS os Não Correspondentes (Anti-Join)

```sql
-- Clientes que NUNCA fizeram pedido (apenas os "órfãos" do LEFT)
SELECT c.Nome
FROM Clientes c
LEFT JOIN Pedidos p ON c.ClienteID = p.ClienteID
WHERE p.ClienteID IS NULL;  -- ← filtra só os sem correspondência
```

---

## 🔧 FUNÇÕES DE MANIPULAÇÃO (Built-in)

### 📝 Funções de STRING

| Função | O que faz | Exemplo | Resultado |
|--------|-----------|---------|-----------|
| `LEN(str)` | Tamanho da string | `LEN('SQL')` | `3` |
| `UPPER(str)` | Tudo maiúsculo | `UPPER('sql')` | `'SQL'` |
| `LOWER(str)` | Tudo minúsculo | `LOWER('SQL')` | `'sql'` |
| `LTRIM(str)` | Remove espaços à esquerda | `LTRIM('  hi')` | `'hi'` |
| `RTRIM(str)` | Remove espaços à direita | `RTRIM('hi  ')` | `'hi'` |
| `TRIM(str)` | Remove dos dois lados | `TRIM(' hi ')` | `'hi'` |
| `SUBSTRING(str,ini,tam)` | Recorta parte da string | `SUBSTRING('ABCDE',2,3)` | `'BCD'` |
| `LEFT(str,n)` | N caracteres da esquerda | `LEFT('SQL Server',3)` | `'SQL'` |
| `RIGHT(str,n)` | N caracteres da direita | `RIGHT('SQL Server',6)` | `'Server'` |
| `REPLACE(str,de,para)` | Substitui texto | `REPLACE('AA BB','AA','CC')` | `'CC BB'` |
| `CHARINDEX(busca,str)` | Posição de um texto | `CHARINDEX('l','Hello')` | `3` |
| `CONCAT(a,b,...)` | Concatena strings | `CONCAT('A','B','C')` | `'ABC'` |

### 🔢 Funções NUMÉRICAS

| Função | O que faz | Exemplo | Resultado |
|--------|-----------|---------|-----------|
| `ROUND(n, decimais)` | Arredonda | `ROUND(2.456, 2)` | `2.46` |
| `FLOOR(n)` | Arredonda para BAIXO | `FLOOR(4.9)` | `4` |
| `CEILING(n)` | Arredonda para CIMA | `CEILING(4.1)` | `5` |
| `ABS(n)` | Valor absoluto | `ABS(-10)` | `10` |
| `POWER(base,exp)` | Potência | `POWER(2,10)` | `1024` |
| `SQRT(n)` | Raiz quadrada | `SQRT(16)` | `4` |

### 📅 Funções de DATA

| Função | O que faz | Exemplo |
|--------|-----------|---------|
| `GETDATE()` | Data/hora atual | `SELECT GETDATE()` |
| `YEAR(data)` | Extrai o ano | `YEAR(GETDATE())` |
| `MONTH(data)` | Extrai o mês | `MONTH(GETDATE())` |
| `DAY(data)` | Extrai o dia | `DAY(GETDATE())` |
| `DATEPART(parte, data)` | Extrai qualquer parte | `DATEPART(WEEKDAY, GETDATE())` |
| `DATEADD(parte, n, data)` | Soma ao período | `DATEADD(DAY, 30, GETDATE())` |
| `DATEDIFF(parte, ini, fim)` | Diferença entre datas | `DATEDIFF(YEAR, Nascimento, GETDATE())` |

---

## 🔄 FUNÇÕES DE CONVERSÃO: CAST vs CONVERT

### Comparativo Direto

| | CAST | CONVERT |
|-|------|---------|
| **Padrão** | SQL Padrão ANSI | Específico do SQL Server |
| **Sintaxe** | `CAST(valor AS tipo)` | `CONVERT(tipo, valor, [estilo])` |
| **Formatar datas** | ❌ Não | ✅ Sim (com estilo) |
| **Portabilidade** | ✅ Alta | ⚠️ Apenas SQL Server |

```sql
-- CAST
SELECT CAST(Preco AS VARCHAR(10)) FROM Produtos;
SELECT CAST('2024-12-31' AS DATE);

-- CONVERT
SELECT CONVERT(VARCHAR(10), GETDATE(), 103); -- DD/MM/AAAA (padrão BR)
SELECT CONVERT(INT, '42');
```

### 📅 Principais Estilos de Data no CONVERT

| Estilo | Formato | Exemplo |
|--------|---------|---------|
| **103** | `DD/MM/AAAA` | 25/12/2024 ← **Brasil** |
| 101 | `MM/DD/AAAA` | 12/25/2024 (EUA) |
| 112 | `AAAAMMDD` | 20241225 |
| 120 | `AAAA-MM-DD HH:MM:SS` | 2024-12-25 08:00:00 |
| 108 | `HH:MM:SS` | 08:30:00 |

---

## 📊 FUNÇÕES DE AGREGAÇÃO E AGRUPAMENTO

### As 5 Funções de Agregação

```
┌──────────────────────────────────────────────────────────┐
│  FUNÇÃO      │  O QUE FAZ            │  IGNORA NULL?     │
├──────────────┼───────────────────────┼───────────────────┤
│  SUM(col)    │  Soma os valores      │  ✅ Sim            │
│  AVG(col)    │  Média dos valores    │  ✅ Sim            │
│  MIN(col)    │  Menor valor          │  ✅ Sim            │
│  MAX(col)    │  Maior valor          │  ✅ Sim            │
│  COUNT(col)  │  Conta registros      │  ✅ Sim            │
│  COUNT(*)    │  Conta TODAS as linhas│  ❌ NÃO ignora     │
└──────────────────────────────────────────────────────────┘
```

### ⚠️ Regra de Ouro do GROUP BY

```
╔══════════════════════════════════════════════════════════════════╗
║  REGRA DE OURO:                                                  ║
║                                                                  ║
║  Toda coluna no SELECT que NÃO está em função de agregação       ║
║  DEVE aparecer no GROUP BY.                                      ║
╠══════════════════════════════════════════════════════════════════╣
║  SELECT Departamento, SUM(Salario)                               ║
║  FROM Funcionarios                                               ║
║  GROUP BY Departamento;  ← obrigatório pois 'Departamento'       ║
║                            não é função de agregação             ║
╚══════════════════════════════════════════════════════════════════╝
```

### WHERE vs HAVING — A Diferença Vital

| | WHERE | HAVING |
|-|-------|--------|
| **Filtra** | Linhas individuais | Grupos |
| **Quando executa** | ANTES do GROUP BY | DEPOIS do GROUP BY |
| **Aceita agregação?** | ❌ Não | ✅ Sim |
| **Exemplo** | `WHERE Salario > 3000` | `HAVING SUM(Salario) > 10000` |

```sql
-- Exemplo completo: departamentos com mais de 5 funcionários
-- que ganham acima de 3000
SELECT Departamento, COUNT(*) AS Total, AVG(Salario) AS MediaSalario
FROM Funcionarios
WHERE Salario > 3000           -- filtra LINHAS antes de agrupar
GROUP BY Departamento
HAVING COUNT(*) > 5            -- filtra GRUPOS depois de agrupar
ORDER BY MediaSalario DESC;
```

---

## 🔁 SUBQUERIES (Consultas Aninhadas)

### Estrutura Visual

```sql
-- ESTRUTURA DE SUBQUERY
SELECT coluna
FROM tabela
WHERE coluna [IN | NOT IN | = | > | <] (
    SELECT coluna          ←── SUBQUERY (consulta interna)
    FROM outra_tabela
    WHERE condição
);
```

### Exemplos com IN e NOT IN

```sql
-- IN: clientes que fizeram pelo menos 1 pedido
SELECT Nome
FROM Clientes
WHERE ClienteID IN (
    SELECT DISTINCT ClienteID
    FROM Pedidos
);

-- NOT IN: clientes que NUNCA fizeram pedido
SELECT Nome
FROM Clientes
WHERE ClienteID NOT IN (
    SELECT DISTINCT ClienteID
    FROM Pedidos
    WHERE ClienteID IS NOT NULL   -- ⚠️ SEMPRE inclua este filtro!
);
```

### ⚠️ Armadilha do NOT IN com NULL

```
╔══════════════════════════════════════════════════════════════╗
║  CUIDADO: Se a subquery retornar qualquer NULL,              ║
║  o NOT IN retorna ZERO linhas!                               ║
║                                                              ║
║  Sempre adicione WHERE coluna IS NOT NULL                    ║
║  dentro da subquery quando usar NOT IN.                      ║
╚══════════════════════════════════════════════════════════════╝
```

---
---

# 🃏 SIMULADO VISUAL — FLASHCARDS DE PEGADINHAS

---

## 🎴 FLASHCARD 1

> **❓ PERGUNTA**
>
> Você executou `SELECT * FROM Clientes WHERE Email = NULL` e não veio nenhum resultado, mesmo sabendo que existem clientes com e-mail nulo. O que está errado?

---

> 💡 **RESPOSTA**
>
> O operador `=` **nunca funciona** com NULL.
> NULL não é um valor, é ausência de valor.
> A comparação `= NULL` sempre retorna UNKNOWN (não TRUE).
>
> **Solução correta:**
> ```sql
> SELECT * FROM Clientes WHERE Email IS NULL
> ```

---

## 🎴 FLASHCARD 2

> **❓ PERGUNTA**
>
> Qual a diferença entre `COUNT(*)` e `COUNT(Email)` quando uma tabela tem 100 linhas mas 20 delas têm Email NULL?

---

> 💡 **RESPOSTA**
>
> - `COUNT(*)` → retorna **100** (conta todas as linhas, incluindo NULLs)
> - `COUNT(Email)` → retorna **80** (ignora os NULLs da coluna Email)
>
> ⚠️ `COUNT(*)` é o único COUNT que não ignora NULL.

---

## 🎴 FLASHCARD 3

> **❓ PERGUNTA**
>
> Você quer saber quais clientes NÃO fizeram pedido. Escreveu:
> `WHERE ClienteID NOT IN (SELECT ClienteID FROM Pedidos)`
> Mas a query retornou **zero linhas**. Por quê?

---

> 💡 **RESPOSTA**
>
> Se a subquery retornar qualquer valor NULL, o `NOT IN` retorna zero linhas.
> Isso ocorre porque `X NOT IN (1, 2, NULL)` é equivalente a `X <> NULL`, que é sempre UNKNOWN.
>
> **Solução:**
> ```sql
> WHERE ClienteID NOT IN (
>     SELECT ClienteID FROM Pedidos
>     WHERE ClienteID IS NOT NULL  -- ← essencial!
> )
> ```

---

## 🎴 FLASHCARD 4

> **❓ PERGUNTA**
>
> Qual a diferença entre `TRUNCATE` e `DELETE` sem WHERE?
> Em qual situação você usaria cada um?

---

> 💡 **RESPOSTA**
>
> | | TRUNCATE | DELETE sem WHERE |
> |-|---------|-----------------|
> | Velocidade | ⚡ Muito rápido | 🐢 Lento |
> | ROLLBACK | DDL — depende do contexto | ✅ DML — sim |
> | Reseta IDENTITY | ✅ Sim | ❌ Não |
> | WHERE | ❌ Impossível | ✅ Possível |
>
> - **TRUNCATE**: Limpar tabela inteira para reuso (mais rápido)
> - **DELETE**: Quando precisa de WHERE ou de rollback granular

---

## 🎴 FLASHCARD 5

> **❓ PERGUNTA**
>
> Qual o resultado de `SELECT AVG(Salario) FROM Funcionarios` quando a tabela tem os salários: 5000, 3000, NULL, 2000?

---

> 💡 **RESPOSTA**
>
> **Resultado: 3333** (e não 2500!)
>
> AVG **ignora NULLs**. Então calcula: (5000 + 3000 + 2000) / **3** = 3333
>
> Se quisesse considerar o NULL como zero:
> ```sql
> SELECT SUM(Salario) / COUNT(*) FROM Funcionarios
> -- Resultado: (10000) / 4 = 2500
> ```

---

## 🎴 FLASHCARD 6

> **❓ PERGUNTA**
>
> Você quer filtrar apenas departamentos cuja soma de salários seja maior que R$ 20.000. Qual instrução está correta?
>
> A) `WHERE SUM(Salario) > 20000`
> B) `HAVING SUM(Salario) > 20000`

---

> 💡 **RESPOSTA**
>
> **✅ Resposta: B — HAVING**
>
> `WHERE` executa **antes** do agrupamento, sobre linhas individuais.
> Funções de agregação (`SUM`, `AVG`, `COUNT`...) só existem **depois** do GROUP BY.
> Por isso, apenas o `HAVING` pode filtrar resultados de agregação.
>
> ```sql
> SELECT Departamento, SUM(Salario)
> FROM Funcionarios
> GROUP BY Departamento
> HAVING SUM(Salario) > 20000;
> ```

---

## 🎴 FLASHCARD 7

> **❓ PERGUNTA**
>
> Qual a diferença entre `LEFT JOIN` e `INNER JOIN`?
> Se você quer ver TODOS os clientes, mesmo os que nunca compraram, qual usar?

---

> 💡 **RESPOSTA**
>
> - **INNER JOIN**: retorna **apenas** os registros com correspondência nos dois lados
> - **LEFT JOIN**: retorna **todos** da tabela da esquerda + correspondências da direita (NULL onde não há)
>
> Para ver todos os clientes (mesmo sem pedido): **LEFT JOIN**
>
> ```sql
> SELECT c.Nome, COUNT(p.PedidoID) AS TotalPedidos
> FROM Clientes c
> LEFT JOIN Pedidos p ON c.ClienteID = p.ClienteID
> GROUP BY c.Nome;
> -- Clientes sem pedido aparecerão com TotalPedidos = 0
> ```

---

```
╔══════════════════════════════════════════════════════════════════════╗
║                                                                      ║
║   🎓 GUIA COMPLETO — SQL SERVER                                      ║
║   Módulos: Modelagem | Linguagem SQL | Junções e Funções Avançadas   ║
║                                                                      ║
║   📌 Dica final: Revise este material 24h após estudar               ║
║   e novamente em 7 dias — técnica de Repetição Espaçada!            ║
║                                                                      ║
╚══════════════════════════════════════════════════════════════════════╝
```**
