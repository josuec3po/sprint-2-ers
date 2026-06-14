# SmartGrid EV — Gestão Inteligente e Sustentável de Eletropostos
**EV Challenge 2026 | Ecossistema GoodWe + FIAP** **Disciplina:** Soluções em Energias Renováveis e Sustentáveis — Sprint 2 (Prova de Conceito Funcional)

## 👥 Equipe
* **Andrei Henrique Santos** — RM: 569440
* **Heitor Maxímus Mucha** — RM: 571407
* **Enrico Marinho de Aquino** — RM: 569338
* **Fernando Lobato Rodrigues** — RM: 569377
* **Josué Franco Braga** — RM: 569174
* **Manoel da Silva Ferreira** — RM: 572045

---

## 1. Visão Geral: A Prova de Conceito
Para a Sprint 2, desenvolvemos um **protótipo funcional simulado** com Interface Gráfica (GUI) em Python/Flet que comprova a viabilidade técnica da nossa solução. O software atua como o "cérebro" de um eletroposto comercial da GoodWe, demonstrando em tempo real como o software pode otimizar o uso da infraestrutura elétrica, evitar desperdícios e promover o uso de energia limpa.

---

## 2. Justificativas Técnicas e Sustentabilidade
A lógica central do nosso simulador foi construída para aplicar diretamente os princípios de eficiência energética e sustentabilidade trabalhados no semestre:

### A. *Load Management* (Gestão Eficiente da Demanda)
* **O problema:** Carregadores "burros" puxam o máximo de energia possível, gerando picos de demanda que sobrecarregam a infraestrutura e obrigam o acionamento de usinas termelétricas (altamente poluentes).
* **A solução no Protótipo:** Nosso algoritmo inteligente (`p_real = min(pot_carregador, limite_obc, limite_rede)`) divide a energia dinamicamente. Se muitos carros conectam ao mesmo tempo, o sistema reduz preventivamente a potência entregue a cada um. Isso "achata a curva" de consumo, protegendo a rede local e garantindo **eficiência energética** sem necessidade de obras caras de reforço elétrico.

### B. Tarifação Dinâmica (Indução de Comportamento Sustentável)
* **O problema:** Motoristas costumam carregar seus veículos no início da noite (horário de ponta), momento em que a geração solar despenca e a rede está mais estressada.
* **A solução no Protótipo:** Implementamos um motor de faturamento dinâmico. O simulador permite aplicar tarifas mais altas no horário de pico e tarifas mais baratas durante o dia (quando a geração fotovoltaica dos inversores GoodWe é abundante). Essa precificação induz o usuário a consumir energia no momento em que ela é **100% renovável e mais barata**, maximizando a sustentabilidade da operação.

---

## 3. Arquitetura do Sistema
O ecossistema simulado foi arquitetado nas seguintes camadas:
1. **Camada de Simulação Física:** Gera perfis de veículos reais (ex: BYD Dolphin, Volvo XC40) com capacidades exatas de bateria (LFP/NMC) e limites do carregador de bordo (OBC).
2. **Camada Lógica (Processamento Assíncrono):** Desenvolvida em `Flet`, a aplicação utiliza loops assíncronos para simular a passagem do tempo e o acúmulo da carga (kWh) sem travar o sistema operacional, permitindo interações em tempo real.
3. **Camada de Comunicação:** O painel emite *logs* estruturados em formato JSON, simulando o padrão de comunicação do protocolo **OCPP** utilizado mundialmente na infraestrutura de recarga.

---

## 4. Diferencial Técnico: Gestão de Tráfego Autônoma
Diferente de sistemas estáticos, nosso simulador implementa um **Motor de Simulação Estocástica de Tráfego**. 

* **Como funciona:** Dentro do loop principal de recarga, o sistema executa um algoritmo probabilístico que simula a chegada e saída de outros veículos no eletroposto em intervalos variáveis.
* **Inteligência de Carga:** Ao detectar uma mudança no número de veículos conectados, o sistema recalcula instantaneamente a potência disponível (*Load Management*), demonstrando na interface do usuário (GUI) o ajuste automático da corrente. 
* **Impacto:** Isso prova que o nosso eletroposto inteligente é capaz de operar com segurança e eficiência, protegendo a rede local contra sobrecargas (Blackouts) sem a necessidade de intervenção humana, garantindo a autonomia operacional do posto GoodWe.
---

## 5. Instruções de Uso (Como rodar o simulador)
Para executar o protótipo funcional em sua máquina, siga os passos abaixo:

**Pré-requisitos:** Python 3.8+ instalado.

1. Clone este repositório:
   ```bash
   git clone https://github.com/josuec3po/sprint-2-ers/

2. Instale o framework Flet (versão utilizada: 0.85.1):
   ```bash
   pip install flet==0.85.1
   ```
3. Execute a aplicação:
   ```bash
   flet run flet_proposta_gw.py
   ```
