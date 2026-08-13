# Problemas Analisados — Semana 1

**Projecto:** RoboNet UJAC  
**Disciplina:** PTP III — Projecto Tecnológico e Profissional III  
**Universidade:** UJAC — Universidade Joaquim Alberto Chissano  
**Docente:** Msc. Armando Correia  
**Data:** Agosto de 2026

**Membros do Grupo:**
- Alípio Anderson Moisés Paco (Código: 2024080003)
- Jocar Célio Elias (Código: 2024080038)

---

## PASSO 2 — Três Propostas de Problemas Reais

### Proposta A — Rede Social Universitária para Comunicação e Partilha de Conteúdos

| Campo | Resposta |
|---|---|
| **Quem é afectado?** | Estudantes e docentes da UJAC |
| **Onde acontece?** | Campus da UJAC — salas de aula, laboratórios, corredores |
| **O que acontece actualmente?** | A comunicação é feita por grupos de WhatsApp informais, e-mails esparsos ou avisos em papel nos murais. Os conteúdos académicos ficam dispersos e difíceis de encontrar. |
| **Consequência** | Estudantes perdem informações importantes, os conteúdos não são centralizados, e não existe um canal oficial organizado para a comunidade académica. |

**Formulação do problema:**  
> Numa universidade, estudantes e docentes enfrentam dificuldade em comunicar e aceder a conteúdos académicos de forma centralizada, causando perda de informações importantes e baixa acessibilidade ao conhecimento partilhado.

---

### Proposta B — Sistema de Segurança do Campus com Detecção de Intrusão

| Campo | Resposta |
|---|---|
| **Quem é afectado?** | Administração da UJAC, seguranças e a comunidade académica em geral |
| **Onde acontece?** | Campus da UJAC — entradas, laboratórios, zonas de equipamentos |
| **O que acontece actualmente?** | A vigilância é feita apenas por seguranças humanos, sem sistemas automáticos de detecção. Fora do horário lectivo, não há monitorização eficaz. |
| **Consequência** | Furtos e intrusões não são detectados a tempo, resultando em perda de equipamentos valiosos (computadores, material de laboratório). |

**Formulação do problema:**  
> Num campus universitário, a ausência de vigilância automática faz com que intrusões fora do horário lectivo não sejam detectadas a tempo, causando perdas de equipamentos e falta de segurança.

---

### Proposta C — Plataforma de Comunicação Universitária com Controlo de Carrinho Robótico em Arena

| Campo | Resposta |
|---|---|
| **Quem é afectado?** | Estudantes da equipa de robótica, docentes e comunidade universitária |
| **Onde acontece?** | Arena de jogos robóticos da UJAC e plataforma digital da universidade |
| **O que acontece actualmente?** | A equipa de robótica da UJAC desenvolve carrinhos robóticos, mas não possui qualquer equipamento ou sistema dedicado para o seu controlo remoto. O manuseamento é feito apenas de forma manual e directa no hardware. Além disso, não existe uma plataforma digital que permita controlar o carrinho remotamente e partilhar conteúdos académicos sobre o projecto. |
| **Consequência** | O projecto de robótica fica isolado dentro de um pequeno grupo, sem visibilidade para a comunidade, sem canal de comunicação integrado, e sem possibilidade de demonstração remota ou colaboração alargada. |

**Formulação do problema:**  
> Na UJAC, a equipa de robótica não dispõe de qualquer sistema dedicado para controlo remoto do carrinho robótico nem de uma plataforma digital integrada para partilha de conteúdos com a comunidade académica, causando isolamento do projecto e ausência de colaboração alargada.

---

## PASSO 3 — Comparação e Decisão

### 3.1. Tabela de Pontuação (escala 1–5)

| Critério | Proposta A (Rede Social) | Proposta B (Segurança) | Proposta C (RoboNet) |
|---|---|---|---|
| **Relevância** — O problema é importante? | 4 | 4 | 5 |
| **Clareza** — Consegue explicar sem termos vagos? | 4 | 5 | 5 |
| **Viabilidade** — Primeira versão no semestre? | 3 | 4 | 5 |
| **Integração** — Combina software, dados, redes, IoT? | 2 | 4 | 5 |
| **Demonstração** — Há entrada e resultado observável? | 3 | 4 | 5 |
| **Acesso** — Consegue obter ambiente de teste? | 4 | 3 | 5 |
| **TOTAL** | **20/30** | **24/30** | **30/30** |

### 3.2. Justificação da Escolha

A **Proposta C — RoboNet UJAC** foi seleccionada pelos seguintes motivos:

1. **Integração natural de IoT**: o carrinho robótico é o componente físico real (Arduino/Raspberry Pi) que comunica com o servidor via rede, satisfazendo o requisito de IoT.
2. **Originalidade**: combina uma rede social académica com controlo de hardware físico, o que é demonstrável de forma clara e rigorosa.
3. **Viabilidade no semestre**: a primeira versão pode ser dividida em módulos independentes (plataforma web + protocolo de controlo), cada um demonstrável separadamente.
4. **Demonstração concreta**: é possível mostrar o carrinho a mover-se a partir de um comando enviado por um utilizador na plataforma web, com resultado totalmente observável.
5. **Contexto real**: resolve a ausência total de um sistema de controlo remoto na equipa de robótica da UJAC.

### 3.3. Problema Escolhido — Frase-Problema Final

> **Na UJAC, a equipa de robótica e os estudantes interessados não dispõem de qualquer sistema dedicado para controlo remoto do carrinho robótico nem de uma plataforma digital integrada para partilha de conteúdos académicos, causando isolamento do projecto de robótica, limitação no manuseamento do protótipo e ausência de colaboração alargada.**

**Estrutura da frase-problema:**
- **Contexto:** Na UJAC
- **Utilizador:** a equipa de robótica e os estudantes interessados
- **Problema:** não dispõem de sistema dedicado para controlo remoto nem de plataforma digital integrada
- **Consequência:** isolamento do projecto, limitação no manuseamento e ausência de colaboração alargada
