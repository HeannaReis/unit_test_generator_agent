
# 🛡️ agente_de_deteccao_de_vulnerabilidades_em_arquiteturas

## 📌 Descrição do Projeto

Este projeto tem como objetivo implementar uma API utilizando **Python**, **FastAPI** e **Azure OpenAI** para detectar vulnerabilidades em diagramas de arquitetura de aplicações. O sistema processa uma imagem de entrada contendo o desenho da arquitetura e gera uma análise de ameaças baseada na metodologia **STRIDE**:

- Falsificação de Identidade (Spoofing)
- Violação de Integridade (Tampering)
- Repúdio (Repudiation)
- Divulgação de Informações (Information Disclosure)
- Negação de Serviço (Denial of Service)
- Elevação de Privilégio (Elevation of Privilege)

## 🎯 Objetivos

- Aplicar técnicas de engenharia de prompt para analisar diagramas de arquitetura.
- Automatizar a modelagem de ameaças utilizando STRIDE.
- Documentar processos técnicos de forma clara e eficaz.
- Compartilhar a jornada de aprendizado e implementação via GitHub.

## 🧠 Tecnologias Utilizadas

- Python
- FastAPI
- Azure OpenAI
- Uvicorn
- Cytoscape (para integração com o frontend)
- GitHub (para documentação e controle de versão)

## 📚 Materiais de Apoio

- [Repositório de Demonstração STRIDE](https://github.com/stride-demo)
- [Exemplo de Text-to-Speech](https://github.com/diegobrunoDIO/Text-to-Speech-DIO)
- [Exemplo de Speech-to-Text](https://github.com/diegobrunoDIO/Speech-to-text-ML-DIO)
- Guia de Markdown do GitHub
- Materiais de Introdução Rápida e Certificação GitHub

## 🚀 Como Começar

Este README serve como documentação inicial do desafio. Você pode optar por:

- Implementar completamente a solução utilizando Azure OpenAI.
- Documentar seu entendimento e processo de aprendizado com exemplos e reflexões.

## 📂 Estrutura Sugerida do Repositório

```
├── README.md
├── api
│   ├── main.py
│   └── stride_analysis.py
├── images
│   └── architecture_example.png
├── frontend
│   └── cytoscape_integration.py
└── docs
    └── threat_modeling_notes.md
```
