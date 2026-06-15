# ⚡ Prova de Conceito Funcional (IoT) - Estação LightWeek

## 📋 Integrantes e RMs
* **Maykon de Lima Silva** — RM: 574022
* **Felipe Pereira Restivo** — RM: 570712
* **Gabriel Rodrigues Zappelloni** — RM: 572060
* **Rodger Costa Rios** — RM: 571438
* **Kenichi Caio Yamamoto** — RM: 569815

**Turma:** 1CCPK  
**Disciplina:** [Nome da sua disciplina]  
**Contexto:** Sprint 2 - Prova de Conceito Funcional (Hardware e IoT)

---

## 1. 🚀 Sobre o Projeto
Este repositório contém a Prova de Conceito (PoC) funcional do projeto **Estação LightWeek**. O objetivo deste protótipo é demonstrar a viabilidade técnica de uma estação de recarga inteligente para veículos elétricos (EVs) utilizando conceitos de Internet das Coisas (IoT), eficiência energética e sustentabilidade.

A simulação foi inteiramente desenvolvida e validada na plataforma **Tinkercad**, integrando microcontroladores, atuadores visuais e sensores de captação de energia renovável.

---

## 2. 🏛️ Arquitetura do Sistema e Justificativas Técnicas

O protótipo físico foi construído com os seguintes componentes:

* **Microcontrolador (Arduino Uno R3):** Atua como a Unidade Central de Processamento da estação. Escolhemos o Arduino por sua precisão na leitura de portas analógicas e fácil integração em sistemas de cidades inteligentes.
* **Painéis Solares Fotovoltaicos:** Conectados à porta analógica `A0`, simulam a captação de energia solar no teto da estação. Eles geram variações de tensão que o Arduino interpreta como a quantidade de energia limpa disponível.
* **3x LEDs (Verde, Amarelo e Vermelho):** Ligados aos pinos digitais 13, 12 e 11. Eles servem como interface visual do hardware para indicar quantas vagas de recarga estão ocupadas no momento.
* **Monitor Serial:** Utilizado como interface de entrada e saída de dados, simulando as requisições de clientes conectando e desconectando seus veículos.
*
*   <img width="1111" height="630" alt="image" src="https://github.com/user-attachments/assets/593d0365-bc88-4700-b167-1b05a11c9888" />


---

## 3. 🌲 Eficiência Energética e Sustentabilidade

A lógica do código embarcado (`.cpp`) foi desenvolvida para atender diretamente aos princípios de sustentabilidade exigidos para o ecossistema urbano:

1. **Gestão Inteligente de Demanda (Peak Shaving):** O sistema possui uma trava de segurança fixada em 100kW. Conforme novos veículos entram na estação, o algoritmo do Arduino divide a potência proporcionalmente entre as baterias (com um teto de 50kW por veículo). Isso garante que a rede pública nunca sofra picos de sobrecarga.
2. **Integração de Energia Renovável (Desconto Verde):** O sensor analógico monitora constantemente as Placas Solares. Quando a geração de energia solar ultrapassa 50% de eficiência no simulador, o sistema entra em modo sustentável e aplica automaticamente um desconto na tarifa de carregamento. Isso incentiva economicamente o uso do carregador nos momentos em que a matriz energética da estação é 100% limpa, poupando o uso de termelétricas locais.

---

## 4. 💻 Instruções de Uso e Reprodução

Para testar o protótipo e reproduzir os cenários de eficiência energética, siga o passo a passo abaixo:

1. Acesse o ambiente do [Tinkercad](https://www.tinkercad.com/).
2. Monte o circuito ligando 3 LEDs nos pinos digitais `13`, `12` e `11` do Arduino, e um conjunto de placas solares conectado à porta `A0`.
3. Copie o código fonte em `C++` disponibilizado neste repositório e cole na aba de código (modo Texto) do Tinkercad.
4. Clique em **Iniciar Simulação** e abra o **Monitor Serial** (rodapé da tela).

### Comandos de Operação (Monitor Serial):
* **`+` (Adicionar Carro):** Simula a entrada de um veículo. Observe os LEDs acendendo e o sistema recalculando a divisão de energia.
* **`-` (Remover Carro):** Simula a saída do veículo e liberação da vaga.
* **`s` (Status Solar):** Força a leitura do status da placa solar.
* 
* <img width="377" height="115" alt="image" src="https://github.com/user-attachments/assets/9199a459-7f22-4644-8316-31a0fd9d12c6" />


### Demonstração de Sustentabilidade:
Durante a simulação rodando, clique em uma das Placas Solares no cenário, arraste o controle de "luz do sol" para o nível máximo e digite `s` no Monitor Serial. O sistema reconhecerá o "clima ensolarado" e exibirá a mensagem de ativação da energia limpa, reduzindo o valor da tarifa em tempo real.
