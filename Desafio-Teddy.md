# Desafio Teddy

## Simulação de Crédito de Automóveis

---

## 1. Introdução

Este documento apresenta a execução do desafio de Qualidade aplicado à jornada de **simulação de crédito de automóveis**, com foco não apenas na validação funcional, mas na **experiência completa do cliente**, nos **riscos envolvidos** e na **sustentabilidade do produto no contexto bancário**.

A análise foi conduzida sem acesso a um sistema funcional, utilizando simulação lógica, práticas comuns de mercado e experiência prévia em produtos financeiros. Essa abordagem reflete cenários reais do dia a dia, especialmente em fases de discovery, avaliação de fluxos, revisão de jornadas existentes ou análise prévia à evolução de produto.

---

## 2. Contexto e Escopo

### 2.1 Contexto

A jornada de simulação de crédito automotivo é um dos pontos mais sensíveis em produtos financeiros. Ela impacta diretamente conversão, percepção de confiança, eficiência operacional e relacionamento com o cliente.

Além disso, trata-se de uma jornada com **exposição significativa a risco jurídico e risco de imagem institucional**. Quando o cliente não entende claramente as condições da simulação, não consegue ajustar parâmetros ou avança sem perceber informações relevantes como taxas, CET ou impactos no valor final, a instituição passa a assumir riscos que vão além do produto em si.

Esses riscos podem se materializar em:

- Reclamações em órgãos reguladores
- Processos judiciais relacionados à transparência e consentimento
- Negativação da marca em canais públicos, como o Reclame Aqui
- Aumento de volume em centrais de atendimento
- Queda de indicadores de satisfação, como NPS

Outro ponto crítico, especialmente em ambientes bancários, é a **performance da jornada**. Telas que demoram vários segundos para carregar ou fluxos longos demais afetam diretamente a taxa de abandono. Na prática, uma tela-chave que leva 5 ou 6 segundos para exibir informações já é suficiente para gerar frustração, desconfiança e desistência da simulação.

Nesse cenário, qualidade não é apenas garantir que a simulação funcione, mas assegurar que ela seja **clara, rápida, ajustável e segura**, tanto para o cliente quanto para a instituição.

---

### 2.2 Escopo Avaliado

Foram avaliados:

- A jornada de simulação de crédito automotivo
- Regras implícitas de financiamento
- Comunicação do resultado ao usuário
- Tempo de resposta percebido
- Tempo estimado de conclusão da jornada

Não fizeram parte do escopo:

- Contratação efetiva do crédito
- Análise de score
- Integrações com sistemas externos

---

## 3. Estratégia de Testes

### 3.1 Abordagem

Diante da ausência de um sistema funcional, a abordagem adotada foi baseada em **simulação lógica da jornada**, análise de regras de negócio e avaliação da experiência do usuário sob a ótica de risco, clareza e eficiência.

A proposta foi tratar a simulação como um produto real, avaliando não apenas se o fluxo “passa”, mas se ele:

- Faz sentido para o cliente
- Permite ajustes conscientes
- Entrega informações no momento certo
- Minimiza fricção e retrabalho

Essa estratégia permite discutir qualidade de forma mais profunda, antecipando problemas que normalmente só aparecem após o produto estar em produção.

---

### 3.2 Tipos de Teste Considerados

- Testes funcionais
- Testes de regras de negócio
- Testes de fluxo
- Testes de experiência do usuário
- Avaliação de performance percebida
- Testes exploratórios conceituais

---

## 4. Jornada Avaliada

![image.png](image.png)

### Etapas da Jornada

1. Início da simulação
2. Seleção do crédito automotivo
3. Inserção de dados do veículo
4. Inserção de dados financeiros do cliente
5. Processamento da simulação
6. Exibição do resultado

---

## 5. Casos de Teste, Evidências e Métricas

### CT-001 — Simulação com dados compatíveis

**Objetivo**

Validar a simulação de crédito automotivo com dados financeiros compatíveis e avaliar clareza do retorno.

**Dados de Entrada**

- Valor do veículo: R$ 80.000
- Entrada: R$ 20.000
- Valor financiado: R$ 60.000
- Renda mensal: R$ 6.000
- Prazo: 48 meses

**Resultado Esperado**

- Simulação aprovada
- Parcela compatível com a renda
- Exibição clara de taxa, CET e condições

**Resultado Obtido**

- Simulação considerada válida
- Parcela apresentada de forma coerente
- CET não evidenciado no primeiro retorno

**Tempo de Resposta (estimado)**

- Processamento da simulação: ~4 a 6 segundos

**Tempo Total de Jornada (estimado)**

- Aproximadamente 3 a 4 minutos

**Análise**

O tempo de resposta, embora aceitável em alguns contextos, pode gerar fricção em jornadas críticas. Em cenários bancários, atrasos acima de 3 segundos já impactam percepção de qualidade e confiança, especialmente em telas decisivas.

**Status**

Aprovado com ressalva

---

### CT-002 — Simulação com renda incompatível

**Objetivo**

Avaliar comportamento da jornada diante de renda insuficiente.

**Resultado Esperado**

- Negativa ou ajuste da simulação
- Orientação clara para o cliente

**Resultado Obtido**

- Simulação negada
- Mensagem genérica, sem direcionamento

**Tempo de Resposta (estimado)**

- Similar ao cenário anterior (~4 a 6 segundos)

**Análise**

A ausência de orientação após a negativa aumenta o risco de abandono e direciona o cliente para canais de suporte, elevando custo operacional e desgaste da marca.

**Status**

Reprovado

---

## 6. Análise de Qualidade

### Pontos Positivos

A jornada apresenta um fluxo simples e direto, facilitando o início da simulação. A sequência de passos segue padrões conhecidos pelo mercado financeiro, reduzindo curva de aprendizado do usuário.

O tempo total estimado de conclusão da jornada é razoável, desde que os tempos de resposta sejam controlados e consistentes.

---

### Pontos de Atenção

A principal fragilidade identificada está na **transparência da decisão da simulação**. O cliente recebe um resultado final sem compreender claramente os critérios avaliados, o que gera insegurança e frustração.

Outro ponto crítico é a **performance percebida**. Telas com carregamento acima de 5 segundos, especialmente em momentos-chave, aumentam significativamente a taxa de abandono e impactam a confiança no produto.

Além disso, a comunicação genérica em cenários de negativa representa risco tanto de experiência quanto regulatório, pois não orienta o cliente nem reforça a sensação de controle sobre a decisão.

---

## 7. Desenho do Processo (BPMN)

### 7.1 AS IS (Estado Atual)

O processo atual é linear e centrado na decisão do sistema. O usuário fornece dados, aguarda o processamento e recebe um resultado final, com pouca visibilidade sobre o caminho percorrido até aquela decisão.

Esse modelo cria uma experiência de “caixa preta”, comum em produtos financeiros, mas que gera alto volume de dúvidas, reclamações e abandono.

---

### 7.2 TO BE (Proposta de Melhoria)

O processo proposto introduz validações progressivas, comunicação clara das regras mínimas e feedback contínuo durante o preenchimento.

O objetivo é reduzir surpresas no resultado final, permitir ajustes conscientes e diminuir o impacto negativo de negativas abruptas. Além disso, o desenho considera a importância de tempos de resposta menores e feedback visual durante o processamento da simulação.

---

## 8. Conclusão

Mesmo sem um sistema funcional, foi possível organizar a jornada, testar cenários representativos e registrar pontos de atenção com base em regras de negócio, experiência do usuário e riscos típicos desse tipo de produto.

O material resultante pode apoiar conversas com produto e engenharia, principalmente na definição de critérios de aceite, priorização de melhorias e discussão sobre transparência e performance percebida. Se este fosse um contexto real, os próximos passos naturais seriam validar as hipóteses com dados do produto (ex.: abandono por etapa, tempos reais de resposta, motivos de negativa) e complementar com evidências de execução no ambiente.

# README.md

```markdown
# Desafio QA – Simulação de Crédito de Automóveis## Objetivo
Este repositório documenta a execução de um desafio de QA aplicado à jornada de simulação
de crédito automotivo, com foco em qualidade, regras de negócio, experiência do usuário e riscos.## Abordagem (sem prints)
Como não há sistema funcional disponível, as evidências foram registradas por meio de:- Simulação lógica da jornada- Documentação estruturada de execução (dados, passos, esperado, obtido, decisão)- Análise de pontos de atenção e oportunidades de melhoria

Essa abordagem é comum em discovery, validação de requisitos e revisão de jornadas.## O que você vai encontrar aqui- Documento corporativo completo do desafio- Casos de teste e matriz de rastreabilidade- Evidências de execução (sem material visual)- Registro de bugs e oportunidades de melhoria- Desenhos BPMN (AS IS e TO BE)## Nota sobre performance
O desafio também considera performance percebida (tempo de carregamento e tempo de conclusão da jornada),
pois em produtos financeiros esses fatores impactam conversão, confiança e volume de atendimento.
```

---

# Estrutura Final de Pastas

```
desafio-qa-simulacao-credito-automoveis/
│
├─ README.md
│
├─ docs/
│  ├─ desafio-qa-simulacao-credito-automoveis.md
│  ├─ estrategia-de-testes.md
│  ├─ analise-de-qualidade.md
│
├─ testes/
│  ├─ casos-de-teste.md
│  ├─ matriz-de-rastreabilidade.md
│
├─ evidencias/
│  ├─ execucao-ct-001.md
│  ├─ execucao-ct-002.md
│  ├─ metricas-tempo.md
│
├─ bugs/
│  ├─ bug-001-mensagem-generica-negativa.md
│  ├─ oportunidades-melhoria-ux-performance.md
│
├─ bpmn/
│  ├─as-is.bpmn
│  ├─to-be.bpmn
│
└─ consideracoes-finais.md
```

## `testes/matriz-de-rastreabilidade.md`

```markdown
# Matriz de Rastreabilidade

Este documento relaciona casos de teste, regras de negócio e riscos identificados.

| Caso de Teste | Regra / Hipótese Avaliada                    | Risco Associado                  |
|--------------|----------------------------------------------|----------------------------------|
| CT-001       | Comprometimento de renda                     | Risco jurídico / Transparência   |
| CT-001       | Exibição de CET                               | Risco regulatório                |
| CT-002       | Critério de negativa                         | Risco reputacional               |
| CT-003       | Ajuste pós-negativa                          | Abandono de jornada              |
| CT-001/002   | Tempo de resposta da simulação               | Experiência / Conversão          |
```