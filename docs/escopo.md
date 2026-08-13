# Escopo da Primeira Versão — RoboNet UJAC

**Projecto:** RoboNet UJAC  
**Disciplina:** PTP III — Projecto Tecnológico e Profissional III  
**Universidade:** UJAC — Universidade Joaquim Alberto Chissano  
**Docente:** Msc. Armando Correia  
**Data:** Agosto de 2026

**Membros do Grupo:**
- Alípio Anderson Moisés Paco (Código: 2024080003)
- Jocar Célio Elias (Código: 2024080038)

---

## Objectivo Geral

> A nossa solução deverá **fornecer uma plataforma digital integrada que permita o controlo remoto do carrinho robótico e a partilha de conteúdos académicos** para **estudantes e docentes da UJAC que acompanham e participam no projecto de robótica universitária**.

---

## PASSO 5 — Funcionalidades Essenciais (primeira versão)

### 5.1. Funções que entram na primeira versão

| Nº | Funcionalidade essencial | Por que é necessária? |
|---|---|---|
| 1 | **Controlo remoto do carrinho robótico** (frente, trás, esquerda, direita, parar) via interface web | É o núcleo do projecto, integrando o componente IoT com controlo remoto dedicado |
| 2 | **Transmissão em tempo real** do estado do carrinho (ligado/desligado, direcção actual) | Necessário para que o utilizador veja o efeito imediato dos seus comandos |
| 3 | **Sistema de autenticação** de utilizadores (registo e login) | Garante que apenas membros autorizados controlam o carrinho e publicam conteúdos |
| 4 | **Feed de publicações** da comunidade (texto e imagens relacionados com o projecto de robótica) | Componente de rede social, promovendo a partilha de conteúdos e acompanhamento do projecto |
| 5 | **Histórico de sessões de controlo** (quem controlou, quando, duração) | Permite rastrear o uso do carrinho e demonstrar o funcionamento do sistema |

### 5.2. Teste de Escopo

- [x] Consigo explicar o projecto numa frase.
- [x] Sei quem utilizará a solução (estudantes e docentes da UJAC ligados à robótica).
- [x] A primeira versão pode ser construída no semestre.
- [x] Existe uma entrada (comando do utilizador) e um resultado observável (movimento do carrinho).
- [x] Sei quais funcionalidades podem ser adiadas.

---

## Funcionalidades Adiadas (versões futuras)

| Funcionalidade adiada | Por que não entra na primeira versão? |
|---|---|
| 1. Transmissão de vídeo ao vivo do carrinho | Requer hardware adicional (câmara) e largura de banda significativa, aumentando a complexidade |
| 2. Sistema de notificações push (e-mail/SMS) | Funcionalidade secundária, mantendo o foco no controlo e na partilha básica |
| 3. Torneios e competições online com múltiplos carrinhos | Requer múltiplos robots e coordenação complexa, fora do âmbito da primeira versão |
| 4. Aplicação móvel nativa (Android/iOS) | A interface web responsiva é suficiente para a primeira versão |
| 5. Sistema de pontuação e leaderboard de desempenho | Funcionalidade gamificada, pertencente a uma versão mais avançada |
| 6. Integração com redes sociais externas (Facebook, Instagram) | Desnecessário na primeira versão, sendo a plataforma interna suficiente |

---

## Critérios de Sucesso da Primeira Versão

| Critério | Como será verificado |
|---|---|
| O utilizador consegue registar-se e fazer login | Teste de autenticação com utilizador real |
| O comando de movimento chega ao carrinho em menos de 500ms | Medição do tempo de resposta com cronómetro |
| O carrinho executa correctamente cada um dos 5 comandos | Demonstração física na arena |
| As publicações aparecem correctamente no feed | Teste com pelo menos 3 publicações de utilizadores diferentes |
| O histórico de sessões fica registado na base de dados | Consulta directa à base de dados após uma sessão |
