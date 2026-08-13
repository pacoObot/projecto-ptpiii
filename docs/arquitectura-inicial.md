# Arquitectura Inicial — RoboNet UJAC

**Projecto:** RoboNet UJAC  
**Disciplina:** PTP III — Projecto Tecnológico e Profissional III  
**Universidade:** UJAC — Universidade Joaquim Alberto Chissano  
**Docente:** Msc. Armando Correia  
**Data:** Agosto de 2026

**Membros do Grupo:**
- Alípio Anderson Moisés Paco (Código: 2024080003)
- Jocar Célio Elias (Código: 2024080038)

---

## Descrição da Solução

### Objectivo Geral

> A nossa solução deverá **fornecer uma plataforma digital integrada** para **controlo remoto do carrinho robótico e partilha de conteúdos académicos** para os estudantes e docentes da UJAC.

### Utilizadores

| Utilizador | Necessidade | Acção que realizará |
|---|---|---|
| **Principal** — Membro da equipa de robótica | Controlar o carrinho remotamente e acompanhar o projecto | Login -> aceder à arena -> enviar comandos ao carrinho -> ver histórico |
| **Secundário** — Estudante/docente da comunidade | Acompanhar o projecto, ver publicações e transmissões | Login -> ver feed -> comentar -> seguir actualizações |
| **Administrador** | Gerir utilizadores, sessões e conteúdos | Aceder ao painel de administração -> gerir permissões -> moderar publicações |

---

## Fluxo Principal de Dados

```
Entrada -> Comunicação -> Processamento -> Armazenamento -> Resultado
```

| Etapa | Descrição | Tecnologia |
|---|---|---|
| **1. Entrada** | O utilizador autenticado clica num botão de direcção no dashboard web | Interface web (HTML/CSS/JS) |
| **2. Comunicação** | O comando é enviado ao servidor via WebSocket em tempo real | WebSocket (ws://) |
| **3. Processamento** | O backend valida o utilizador e traduz o comando para instrução MQTT | Servidor Node.js / Python |
| **4. Armazenamento** | O comando e o timestamp são guardados no histórico de sessão | Base de dados (SQLite / PostgreSQL) |
| **5. Resultado** | O carrinho recebe a instrução e executa o movimento; o estado é actualizado no dashboard | Arduino/Raspberry Pi + broker MQTT |

### Fluxo da Rede Social

```
Utilizador -> Formulário web -> API REST -> Base de dados -> Feed de todos os utilizadores
```

---

## Componentes e Responsabilidades

### Tabela de Componentes

| Componente | É necessário? | Responsabilidade no projecto |
|---|---|---|
| **Utilizador** | Sim | Interage com o dashboard e com o feed social |
| **Aplicação Web** | Sim | Interface de controlo do carrinho e rede social |
| **Backend / Servidor** | Sim | Processa comandos, autentica utilizadores, expõe API REST e WebSocket |
| **API REST** | Sim | Gere publicações, utilizadores, histórico e autenticação |
| **Base de dados** | Sim | Armazena utilizadores, publicações, sessões e histórico de comandos |
| **Rede / WebSocket** | Sim | Comunicação em tempo real entre o dashboard e o servidor |
| **Broker MQTT** | Sim | Protocolo de mensagens entre o servidor e o carrinho robótico |
| **Dispositivo IoT (Arduino/RPi)** | Sim | Recebe comandos MQTT e activa os motores do carrinho |
| **Segurança** | Sim | Autenticação JWT, controlo de acesso por função (role-based) |
| **Testes** | Sim | Testes funcionais dos comandos, latência e publicações |

### Responsabilidades Detalhadas

| Componente | O que recebe? | O que faz? | O que produz? |
|---|---|---|---|
| **Frontend (Web)** | Acções do utilizador (cliques, formulários) | Envia comandos via WebSocket e pedidos REST | Interface actualizada, estado do carrinho |
| **Backend (Servidor)** | Pedidos HTTP e mensagens WebSocket | Valida, processa e encaminha comandos; gere sessões | Respostas JSON, publicações MQTT, registos na BD |
| **Broker MQTT** | Mensagens do backend (tópico: `robonet/control`) | Encaminha mensagens para os subscritores | Instrução ao carrinho robótico |
| **Carrinho IoT** | Instrução MQTT (ex: `MOVE_FORWARD`) | Activa os motores conforme o comando | Movimento físico; envia estado de volta (tópico: `robonet/status`) |
| **Base de Dados** | Dados de utilizadores, publicações, comandos | Armazena, organiza e devolve informação consultada | Histórico, feed de publicações, relatórios |
| **API REST** | Pedidos HTTP autenticados | Valida token JWT, aplica regras de negócio | JSON com dados ou mensagem de erro |

---

## Diagrama de Arquitectura

```
+-------------------------------------------------------------+
|                    UTILIZADOR / BROWSER                     |
|           Dashboard de Controlo + Feed Social               |
+-----------------------+-------------------------------------+
                        | HTTPS / WebSocket (wss://)
                        v
+-------------------------------------------------------------+
|                  BACKEND / SERVIDOR                         |
|  +-----------------+    +-------------------------------+   |
|  |   API REST      |    |   Servidor WebSocket          |   |
|  |  (utilizadores, |    |  (comandos em tempo real)     |   |
|  |  publicações,   |    +--------------+----------------+   |
|  |  histórico)     |                   |                    |
|  +--------+--------+                   |                    |
|           |                            |                    |
|  +--------v----------------------------v----------------+   |
|  |              LÓGICA DE NEGÓCIO                       |   |
|  |  Autenticação JWT . Controlo de Acesso . Validação   |   |
|  +--------+----------------------------------+----------+   |
|           |                                  |              |
|  +--------v--------+              +----------v-----------+  |
|  |  BASE DE DADOS  |              |   BROKER MQTT        |  |
|  |  (utilizadores, |              |  (Mosquitto)         |  |
|  |  publicações,   |              |  tópico:             |  |
|  |  sessões,       |              |  robonet/control     |  |
|  |  histórico)     |              |  robonet/status      |  |
|  +-----------------+              +----------+-----------+  |
+----------------------------------------------|--------------+
                                               | MQTT (TCP)
                        +----------------------v--------------+
                        |       CARRINHO ROBÓTICO (IoT)       |
                        |   Arduino / Raspberry Pi            |
                        |   Cliente MQTT . Driver de Motores  |
                        |   Ponte H . Motores DC              |
                        +-------------------------------------+
                                        |
                              Movimento físico
                              na arena de jogos
```

---

## Desafios e Pontos de Falha

| Desafio | Possível consequência | Estratégia de mitigação |
|---|---|---|
| **Latência da rede** | Atraso entre comando e movimento | Usar WebSocket em vez de HTTP polling; optimizar broker MQTT |
| **Falha de rede Wi-Fi** | Carrinho perde ligação ao servidor | Implementar watchdog no firmware: parar motores se não receber comando em 2s |
| **Acesso simultâneo** | Dois utilizadores enviam comandos ao mesmo tempo | Fila de controlo exclusivo — só um utilizador controla de cada vez (lock de sessão) |
| **Credenciais expostas** | Token JWT comprometido dá acesso indevido | Tokens com expiração curta (30 min); renovação automática |
| **Falha do broker MQTT** | Comandos não chegam ao carrinho | Broker local no mesmo servidor; monitorização de disponibilidade |

---

## Segurança

| Aspecto | Medida |
|---|---|
| **Dados sensíveis** | Palavras-passe dos utilizadores, tokens JWT, configuração da rede Wi-Fi do carrinho |
| **Quem pode controlar o carrinho?** | Apenas utilizadores com função `robotics_member` ou `admin` |
| **Quem pode publicar no feed?** | Qualquer utilizador autenticado |
| **Quem pode moderar/apagar?** | Apenas `admin` |
| **Autenticação** | JWT com expiração de 30 minutos |
| **Protecção da comunicação** | HTTPS para REST; WSS para WebSocket; TLS para MQTT |
| **Credenciais no Git** | NUNCA — usar variáveis de ambiente (.env excluído via .gitignore) |

---

## Plano de Testes

| ID | Entrada | Condição inicial | Operação | Resultado esperado |
|---|---|---|---|---|
| CT-01 | Utilizador clica `FRENTE` | Carrinho ligado, broker activo, sessão de controlo activa | Enviar comando via WebSocket | Carrinho move-se para a frente; estado actualizado no dashboard |
| CT-02 | Utilizador clica `PARAR` | Carrinho em movimento | Enviar comando `STOP` | Carrinho para imediatamente (<500ms) |
| CT-03 | Utilizador não autenticado tenta controlar | Sessão inválida | Pedido de controlo via WebSocket | Servidor recusa com erro 401 |
| CT-04 | Publicação com texto e imagem | Utilizador autenticado | Submeter formulário de publicação | Publicação aparece no feed de todos os utilizadores |
| CT-05 | Rede Wi-Fi interrompida | Carrinho em movimento | Perda de ligação ao broker | Carrinho para automaticamente após 2 segundos |

---

## Protocolos de Comunicação

| Comunicação | Protocolo | Justificação |
|---|---|---|
| Browser <-> Servidor (dados) | HTTPS / REST | Seguro, padrão, suportado por todos os browsers |
| Browser <-> Servidor (comandos tempo real) | WebSocket (WSS) | Baixa latência, bidirecional, ideal para controlo em tempo real |
| Servidor <-> Carrinho | MQTT | Protocolo leve, desenhado para IoT, baixo consumo de largura de banda |
