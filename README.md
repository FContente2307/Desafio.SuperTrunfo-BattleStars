# Desafio.SuperTrunfo-BattleStars
Jogo de cartas Super Trunfo inspirado em naves espaciais

# 🚀 Super Trunfo - BattleStars

Bem-vindo ao projeto **Super Trunfo - BattleStars**!  
Este jogo segue a mecânica clássica do Super Trunfo, onde os jogadores comparam atributos das cartas para determinar a mais forte.  
O tema escolhido é **Naves Espaciais**.

---

## 🎮 Níveis do Desafio

O projeto está dividido em três níveis de complexidade:

### 🟢 Nível Novato
- **Objetivo:** Criar o sistema básico de cadastro das cartas.
- **Atributos das cartas:**
  - Nome
  - Categoria
  - Tipo
  - Coleção
  - Código da carta
  - Ataque
  - Defesa
  - Tamanho (m)
  - Peso (toneladas)
  - Velocidade (km/s)
  - Resistência
  - Tripulação
  - Carga
  - Armamentos
- **Funcionalidades:**
  - Cadastro das cartas via terminal (entrada com `scanf`).
  - Exibição organizada dos dados cadastrados (saída com `printf`).

---

### 🟡 Nível Aventureiro
- **Objetivo:** Expandir o sistema com propriedades calculadas.
- **Novas regras:**
  - Resistência inicial = 1000.
  - **Cálculo de dano:**
    - Se `ataque >= defesa`: diferença subtraída da resistência.
    - Se `ataque <= defesa`: ataque reduz a defesa até zerar.
  - Conversão de atributos para unidades reais:
    - Velocidade em km/s.
    - Peso em toneladas.
    - Tamanho em metros.
  - Tripulação, carga e armamentos passam a influenciar o poder da nave:
    - Tripulação: número de pessoas necessárias para operar.
    - Carga: capacidade de transporte em toneladas.
    - Armamentos: quantidade de sistemas ofensivos disponíveis.
- **Funcionalidades:**
  - Exibição dos cálculos junto às propriedades da carta.

---

### 🔴 Nível Mestre
- **Objetivo:** Implementar comparações entre cartas.
- **Novas regras:**
  - Cada carta possui um **Super Poder** = soma de todos os atributos.
  - Comparação entre duas cartas:
    - **Tripulação:** vence a carta com menor valor (mais eficiente).
    - **Carga e Armamentos:** vence a carta com maior valor.
    - **Outros atributos (ataque, defesa, velocidade, resistência, etc.):** vence maior valor.
- **Funcionalidades:**
  - Comparação automática entre duas cartas.
  - Exibição clara do vencedor em cada atributo.

---

## 📥 Entrada e 📤 Saída
- **Entrada:** Usuário insere os dados das cartas interativamente pelo terminal.  
- **Saída:** Sistema exibe os dados e cálculos de forma clara e organizada.

---

## 🛡️ Objetivo Final
Ao concluir os três níveis, você terá:
- Um sistema completo de cadastro de cartas.
- Cálculos automáticos de atributos.
- Comparações entre cartas para determinar vencedores.

---
