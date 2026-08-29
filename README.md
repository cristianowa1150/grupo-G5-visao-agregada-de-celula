> **Tema: G5 — Visão Agregada da Célula**

Este repositório documenta a ingestão, o tratamento (ETL) e a análise exploratória das métricas de desempenho de rádio de uma célula Open RAN.

---

## Origem dos Dados
Os dados analisados foram gerados pelo professor em um laboratório Open5GS + OAI. 
Dados capturados via Interface E2 e salvos no arquivo plano `kpm.jsonl` (Bronze) e estruturados e tipados na tabela `kpm_samples` do banco `kpm.sqlite` (Silver).

---

## Fuso Horário (Timezone)
Com base nos registros da coluna `"trained_at" (ex: "2026-08-04T20:44:22.310716+00:00"` dos arquivos kpm.sqlite/kpm.jsonl, o padrão usado é o UTC, visto o sufixo `+00:00`.

---

## Gaps/Limitações

• **Limitação do Simulador:** O RFSIM assume condições de propagação ideais. Ele não mede o impacto de barreiras físicas, condições climáticas, interferências ou mobilidade.

• **Amostra Pequena:** O experimento coleta apenas 100 amostras, o que limita o estudo a um evento isolado de surto e recuperação. Ele é incapaz de medir padrões de tráfego que mudam ao longo de horas, dias, meses ou exceções como feriados comerciais.

• **Poucos UEs:** O laboratório com Open5GS + OAI não possui muitos UEs conectados, o que por si só distorce o que seria esperado de um ambiente real com centenas de usuários disputando recursos em uma mesma antena.

---

## Ética/Licença

Os dados e códigos relacionados ao projeto consideram licenciamento de código aberto (Open Source), mas em um cenário comercial real, os rApps/xApps poderiam utilizar licenciamento proprietário.

Do ponto de vista ético, a coleta de dados é restrita à finalidade de otimização de rede, em conformidade com a LGPD; ademais, por se tratar do tema "Visão Agregada da Célula", as métricas são consolidadas de forma macro, eliminando a individualização dos dados dos usuários.

Por fim, o código precisaria ser avaliado em produção pelos administradores da rede para mitigar vieses algorítmicos e garantir que as políticas aplicadas pelas IAs não penalizem injustamente usuários ou grupos específicos.

---

## KPIs Preliminares (Visão Agregada da Célula)

* **PRB Médio da Célula (`RRU.PrbTotUl`):** Avalia a ocupação física de infraestrutura. Sai de um consistente 2.00% na fase de Normal (baseline) e atinge a saturação crítica de 97.33% na fase com carga (stress) e voltando para 2,95 na fase de recuperação (recovery)
* **Vazão Total Escoada pela Célula (`DRB.UEThpUl`):** Mede a capacidade total de tráfego suportada pela célula. Justifica-se o uso da soma das taxas dos usuários ativos, com valor total de 74,4kbps (Baseline), saltando para 4.703.025,11kbps (stress) para quantificar o volume macro de dados que o emulador conseguiu processar e voltando para 172.386,84kbps (Recovery)


---

## O que o indicador não prova

Embora os indicadores da Visão Agregada da Célula (PRB Médio e Throughput total) mostrem a saúde, a carga e a capacidade global da antena de rádio, eles não provam a Qualidade de Experiência (QoE) individualizada de cada usuário. Por se tratarem de métricas macro consolidadas, o comportamento médio da célula atua como uma máscara estatística: a antena pode apresentar indicadores globais saudáveis enquanto um usuário específico, localizado na borda de cobertura ou sofrendo interferência severa, experimenta degradação crítica ou queda completa de conexão.

---

## Formulas

1) **PRB Médio da Célula (Média Aritmética):**
`PRB_Médio = (RRU.PrbTotUl_1 + RRU.PrbTotUl_2 + ... + RRU.PrbTotUl_n) / n`

Onde *n* é o número total de amostras da fase.
No script corresponde à linha:
`json_extract(payload_json, '$."RRU.PrbTotUl"')`

2) **Vazão Total da Célula (Somatório Agregado):**
`Vazão_Total = DRB.UEThpUl_1 + DRB.UEThpUl_2 + ... + DRB.UEThpUl_n`

*Justificativa:* Representa o volume acumulado de tráfego escoado pela antena ao longo daquela fase.
No script corresponde à linha:
`json_extract(payload_json, '$."DRB.UEThpUl"')`

---

## Texto Operacional de Otimização (Interface A1)
Os passos da automação em malha fechada (*Closed-Loop*) são:
1. O pipeline monitora as métricas via interface E2 utilizando o algoritmo `robust-baseline-mad`.
2. O arquivo `model.json` estabelece os valores considerados saudáveis da célula (medianas de 2.0% de PRB e 0.0 ms de Delay).
3. Durante o estresse, a rede atingiu 99.0% de PRB e 154.88 ms de Delay, conforme registrado no `decision.json`. Aplicando a trava estatística `mad_floor: 1.0`, os desvios calculados superaram o limite de tolerância (`score_threshold: 3.5`).
4. Como o requisito mínimo de duas métricas simultâneas foi ultrapassado, o Non-RT RIC gerou a política A1 (`decision.json`), reconfigurando os parâmetros de QoS (`priorityLevel: 10`) para mitigar a carga e restabelecer a estabilidade da antena.

---

## Guia de Reprodução
Para executar e validar esta análise no ambiente de destino:

1) Montar no google drive os diretórios "notebooks" (contendo o script) e "datasets/kpm-ue-tp-sample" contendo os arquivos de dados (principalmente kpm.sqlite / kpm.jsonl)

2) Garanta a instalação das bibliotecas de ciência de dados:
   ```bash
   pip install pandas matplotlib seaborn
   ```

3) Execute os notebooks na ordem lógica do pipeline de dados:
   * **Primeiro (`aula03_etl_kpm.ipynb`):** Rodar este caderno para processar a esteira de engenharia de dados (ETL). Ele extrairá os dados brutos, fará o parser dos payloads estruturados e gerará automaticamente a pasta e os artefatos de saída limpos em `derived/` (`Derived.csv` e `Derived.json`).
   * **Segundo (`aula03_eda_kpm.ipynb`):** Rodar este caderno para executar a análise exploratória (EDA) baseada na tabela tipada e calcular as métricas agregadas da célula por fase.

4) A execução dos notebooks atualizará a pasta de entrega e exportará automaticamente os dois arquivos visuais na pasta `kpm-ue-tp-sample/Figures/`:
   * `plot1_serie_por_fase.png`: Gráfico de linha temporal correlacionando a rampa de carga de rádio (Vazão) com as fases lógicas do experimento.
   * `plot2_boxplot_PRB.png`: Distribuição em boxplot do PRB e do Delay, demonstrando de forma analítica o impacto do estresse na infraestrutura e na experiência do canal de dados.
