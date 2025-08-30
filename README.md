# Super Trunfo de Cidades 🃏🌍

Este projeto é uma versão inicial do jogo **Super Trunfo de Países**, desenvolvido em **C**, onde o objetivo é cadastrar e exibir informações sobre **duas cartas de cidades**.

No **nível aventureiro**, além dos dados básicos, o programa também calcula e exibe:
- **Densidade Populacional** (hab/km²)
- **PIB per Capita** (reais por habitante)

---

## 📌 Objetivo

Praticar:
- Leitura de dados do usuário (`scanf`);
- Armazenamento em variáveis apropriadas (`char`, `int`, `float`, `string`);
- Realização de cálculos simples em C;
- Exibição organizada dos dados na tela.

---

## 📖 Funcionalidades

- Cadastro de **duas cartas** com os seguintes atributos:
  - Estado (A–H)
  - Código da Carta (ex: `A01`, `B03`)
  - Nome da Cidade
  - População
  - Área (em km²)
  - PIB (em bilhões de reais)
  - Número de Pontos Turísticos
- Cálculo automático de:
  - **Densidade Populacional** = População ÷ Área
  - **PIB per Capita** = (PIB × 1.000.000.000) ÷ População
- Exibição organizada de todas as informações.

---

## 🖥️ Exemplo de uso

### Entrada do usuário
```
Cadastro da Carta 1:
Digite o Estado (A-H): A
Digite o Código da Carta (ex: A01): A01
Digite o Nome da Cidade: São Paulo
Digite a População: 12325000
Digite a Área (km²): 1521.11
Digite o PIB (em bilhões): 699.28
Digite o Número de Pontos Turísticos: 50

Cadastro da Carta 2:
Digite o Estado (A-H): B
Digite o Código da Carta (ex: B02): B02
Digite o Nome da Cidade: Rio de Janeiro
Digite a População: 6748000
Digite a Área (km²): 1200.25
Digite o PIB (em bilhões): 300.50
Digite o Número de Pontos Turísticos: 30
```

### Saída do programa
```
Carta 1:
Estado: A
Código: A01
Nome da Cidade: São Paulo
População: 12325000
Área: 1521.11 km²
PIB: 699.28 bilhões de reais
Número de Pontos Turísticos: 50
Densidade Populacional: 8102.47 hab/km²
PIB per Capita: 56724.32 reais

Carta 2:
Estado: B
Código: B02
Nome da Cidade: Rio de Janeiro
População: 6748000
Área: 1200.25 km²
PIB: 300.50 bilhões de reais
Número de Pontos Turísticos: 30
Densidade Populacional: 5622.24 hab/km²
PIB per Capita: 44532.91 reais
```

---

## 🛠️ Tecnologias

- Linguagem: **C**
- Compilador sugerido: **GCC** (`gcc`)

---

## ▶️ Como compilar e executar

No terminal:

```bash
# Compilar
gcc super_trunfo.c -o super_trunfo

# Executar
./super_trunfo
```

---

## ⚠️ Limitações (neste nível)

- Apenas duas cartas podem ser cadastradas;
- Não há comparação entre cartas ainda;
- Não utiliza estruturas de repetição ou decisão (código 100% sequencial).

---

## 🚀 Próximos Passos

- Adicionar mais cartas;
- Implementar lógica de comparação (ex: População vs População);
- Criar menu interativo para jogar;
- Modularizar o código com funções.

---
Feito com ❤️ para treinar C e se divertir com Super Trunfo!