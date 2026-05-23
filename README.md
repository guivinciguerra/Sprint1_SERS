# ChargeGrid Intelligence

**Transformando cada recarga em inteligência acionável**

Projeto desenvolvido para o **EV Challenge 2026 – Sprint 1**, em parceria com a FIAP e a GoodWe.

<br>

## Sobre o Projeto

O **ChargeGrid Intelligence** é uma plataforma inteligente de gerenciamento energético para eletropostos, criada para resolver problemas relacionados ao crescimento da mobilidade elétrica e à falta de inteligência operacional em estações de recarga.

A solução integra:

* Controle inteligente de demanda energética
* Inteligência Artificial para previsão de consumo
* Billing automatizado
* Integração com energia solar
* Relatórios ambientais e métricas ESG
* Monitoramento em tempo real

O objetivo é transformar eletropostos convencionais em uma infraestrutura inteligente, sustentável e preparada para o futuro da mobilidade elétrica.

<br>

## Equipe

**Equipe 3 — EV Challenge 2026**

Integrantes do grupo:

- Bernardo Zauza Amorim
- Bruno Almeida De Oliveira
- Gabriel Góes Nunes Pereira
- Guilherme Vinciguerra Carvalho
- Marcos Peterson Martins Pereira
- Matheus Jorge Santana

<br>

# Problema Identificado

Atualmente, muitos eletropostos operam de forma isolada e sem inteligência energética.

Os principais problemas identificados foram:

## Falta de Controle de Demanda

Quando vários veículos realizam recarga simultaneamente, especialmente em horários de pico, ocorre:

* Sobrecarga da rede elétrica
* Risco de disparo do fusível principal
* Baixa eficiência energética
* Instabilidade operacional


## Ausência de Sistema de Billing

A linha **GW7K-HCA-20 (HCA G2)** da GoodWe não possui uma solução nativa de cobrança automatizada.

Isso dificulta:

* Monetização dos carregadores
* Uso comercial dos eletropostos
* Gestão financeira das recargas


## Dados Não Estruturados

Os dados gerados durante as recargas normalmente não são utilizados de forma estratégica.

Consequências:

* Desperdício energético
* Falta de insights operacionais
* Dificuldade na tomada de decisão
* Ausência de métricas ambientais


## Crescimento da Mobilidade Elétrica

O mercado brasileiro de veículos elétricos ultrapassou:

<br>

# **300 mil veículos em 2025**

Com crescimento estimado de aproximadamente **40% ao ano**, aumentando ainda mais a necessidade de soluções inteligentes para gestão energética.

<br>

# Solução Proposta

## ChargeGrid Intelligence Platform

O projeto propõe uma camada de inteligência sobre o ecossistema da GoodWe, conectando hardware, software, dados e inteligência artificial.

<br>

## Principais Funcionalidades

### Controle Inteligente de Demanda

Leitura via **Modbus RS-485** utilizando smart meters para:

* Monitorar consumo em tempo real
* Ajustar dinamicamente a potência dos carregadores
* Evitar picos de consumo
* Proteger a infraestrutura elétrica


### Inteligência Artificial & Predição

Utilização de modelos de Machine Learning para:

* Previsão de picos de demanda
* Otimização do uso energético
* Distribuição inteligente de carga
* Redução de desperdícios


### Billing Inteligente

Sistema próprio de cobrança com:

* QR Code
* RFID
* Tarifação dinâmica
* Integração com gateways de pagamento
* Sessões faturadas automaticamente


### Prioridade Solar

Integração com inversores solares da GoodWe para:

* Maximizar o uso de energia fotovoltaica
* Reduzir dependência da rede elétrica
* Reduzir emissões indiretas
* Melhorar eficiência energética

<br>

# Sustentabilidade e Energias Renováveis

Os conceitos de sustentabilidade são a base do projeto.

## Redução de Emissões

Veículos elétricos podem reduzir em até:

# **~80% das emissões de CO₂**

em comparação com veículos a combustão interna.


## Uso Inteligente de Energia Solar

O modo **Prioridade Solar** permite que os veículos sejam carregados prioritariamente utilizando energia fotovoltaica.

Benefícios:

* Menor impacto ambiental
* Maior aproveitamento da geração solar
* Redução do consumo da concessionária


## Eficiência Energética

O controle dinâmico de carga permite:

* Evitar desperdícios
* Reduzir perdas energéticas
* Maximizar a infraestrutura instalada
* Melhor distribuição de potência


## Relatórios Ambientais

Cada sessão de recarga gera métricas como:

* CO₂ evitado
* Energia renovável utilizada
* Economia financeira
* Indicadores ESG

<br>

# Arquitetura Técnica

A arquitetura foi dividida em cinco camadas:

## Hardware

* Carregadores GoodWe
* Smart Meter
* Inversor Solar


## Comunicação

* Modbus RS-485
* SEMS+
* Wi-Fi / LAN


## Backend

Tecnologias utilizadas:

* Python
* FastAPI
* PostgreSQL
* Scheduler


## IA & Analytics

* Machine Learning
* Predição de consumo
* Tarifação dinâmica
* Dashboards analíticos


## Usuário Final

Acesso através de:

* Plataforma Web
* Aplicativo Mobile
* RFID
* QR Code
* Relatórios PDF

<br>

# Modelo de Negócio

## Pay-per-Use

Voltado para:

* Shoppings
* Estacionamentos
* Varejo

Características:

* Cobrança por kWh
* QR Code e RFID
* Faturamento automático


## Assinatura Mensal

Focado em:

* Frotas corporativas
* Empresas com múltiplos veículos

Inclui:

* Franquia energética
* Relatórios ESG
* Controle de consumo


## SaaS para Gestores

Solução para operadores de múltiplos eletropostos.

Recursos:

* Dashboard em tempo real
* Alertas preditivos
* Integração com sistemas prediais (BMS)

<br>

# Diferenciais da Solução

- Integração com energia solar
- Controle inteligente de demanda
- IA aplicada à mobilidade elétrica
- Billing automatizado
- Métricas ESG integradas
- Arquitetura escalável
- Plataforma orientada a dados
- Sustentabilidade aplicada na prática

<br>

# Tecnologias Utilizadas

| Categoria      | Tecnologias               |
| -------------- | ------------------------- |
| Backend        | Python, FastAPI           |
| Banco de Dados | PostgreSQL                |
| Comunicação    | Modbus RS-485, Wi-Fi, LAN |
| IA             | Machine Learning          |
| Hardware       | GoodWe GW7K-HCA-20        |
| Frontend       | Web App / Mobile          |
| Integração     | SEMS+                     |

<br>

# Impactos Esperados

O projeto busca:

* Reduzir desperdícios energéticos
* Melhorar eficiência operacional
* Incentivar uso de energia renovável
* Facilitar monetização de eletropostos
* Preparar a infraestrutura para o crescimento da mobilidade elétrica
* Gerar dados estratégicos para tomada de decisão

<br>

# Vídeo de Apresentação

O vídeo pitch da Sprint 1 apresenta:

* Problema identificado
* Contexto do mercado
* Solução proposta
* Arquitetura técnica
* Sustentabilidade
* Viabilidade de negócio

> Link do vídeo: https://youtu.be/xsySuqqgDqE

<br>

# Próximos Passos

Para as próximas sprints, o projeto pretende:

* Desenvolver protótipo funcional
* Implementar dashboards em tempo real
* Evoluir os modelos de IA
* Integrar billing completo
* Criar aplicativo mobile
* Realizar testes com cenários reais

<br>

# Conclusão

O crescimento da mobilidade elétrica exige soluções cada vez mais inteligentes, sustentáveis e integradas.

O **ChargeGrid Intelligence** une:

* Inteligência Artificial
* Energia Renovável
* Gestão Energética
* Mobilidade Elétrica

em uma única plataforma, capaz de transformar eletropostos comuns em infraestruturas inteligentes e sustentáveis para o futuro.

<br>

# Parceria

Projeto desenvolvido para o **EV Challenge 2026** em parceria com:

* FIAP
* GoodWe