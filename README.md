# ⚙️ Relatório 09 — Funções na Oficina de Cálculo da LEMA

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Open In Colab](https://img.shields.io/badge/Open%20in%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/rodrimelo/ppge-pad-relatorio-09-rodrigo-melo/blob/main/relatorio-09-rodrigo-melo.ipynb)
[![PPGE/UFPB](https://img.shields.io/badge/PPGE%2FUFPB-2026.2-004A8F?style=for-the-badge)](https://sigaa.ufpb.br/)

---

## 🪪 Identificação

| Campo | Informação |
|---|---|
| **Aluno** | Rodrigo Massao Yoshihara de Albuquerque Melo |
| **Matrícula** | `20261002321` |
| **Disciplina** | Programação e Análise de Dados com Python |
| **Módulo** | Módulo 11.0 — Funções (`def`, `return`, escopo, docstrings, *type hints*, `*args`/`**kwargs` e `lambda`) |
| **Professor** | Prof. Dr. Hilton Ramalho (`hilton.martins@academico.ufpb.br`) |
| **Curso / Laboratório** | Programa de Pós-Graduação em Economia (PPGE/UFPB) · LEMA-UFPB |
| **Período** | 2026.2 |

---

## 📖 Sobre o Projeto

Este repositório contém a resolução comentada das **10 questões práticas** do **Relatório 09** da disciplina *Programação e Análise de Dados com Python*.

Ambientado na **oficina de cálculo da LEMA Consultoria Econômica**, o relatório foca na modularização de código segundo o princípio **DRY (*Don't Repeat Yourself*)**: encapsular regras de negócio econômicas e financeiras — como cálculo de tributos, análise de crédito, IRPF progressivo, juros compostos, financiamento, registro de aportes, checkout e simulação previdenciária — em **funções limpas, reutilizáveis, documentadas e testáveis**, utilizando exclusivamente recursos nativos do Python.

---

## 🎯 Objetivos de Aprendizagem

- Projetar funções reutilizáveis com `def`, diferenciando corretamente **parâmetros** e **argumentos**.
- Separar a lógica de cálculo (`return`) da exibição de resultados (`print()`), entendendo o retorno implícito `None` e a composição entre funções.
- Aplicar **retorno antecipado (*guard clauses*)** para simplificar validações e tabelas progressivas (como o IRPF).
- Empacotar e desempacotar **retornos múltiplos** via tuplas.
- Compreender **escopo de variáveis (regra LEGB)** e os benefícios de escrever **funções puras** (sem `global` e sem mutação silenciosa de listas recebidas).
- Documentar funções profissionalmente com **docstrings** (`Args` / `Returns`), ***type hints*** e **parâmetros com valor padrão**.
- Dominar o uso seguro de **argumentos posicionais e nomeados** e evitar a **armadilha de argumentos padrão mutáveis** usando o sentinela `None`.
- Trabalhar com número variável de argumentos (`*args`, `**kwargs`) e desempacotamento (`*lista`, `**dicionario`) na chamada.
- Combinar **funções anônimas (`lambda`)** com funções de ordem superior (`sorted`, `map`, `filter`) em análises de carteiras de ativos e previdência.

---

## 🗂️ Estrutura das Questões

| # | Questão | Mesa / Tema | Conceitos Principais | Funções Implementadas |
|:-:|:---|:---|:---|:---|
| **01** | Uma média, três estados | Estatísticas regionais | `def`, parâmetros vs. argumentos e princípio DRY | `calcular_media`, `emitir_alerta_copom`, `saudar` |
| **02** | O imposto que não volta | Tributação | `return` vs. `print()`, `None` e composição de funções | `calcular_imposto_print`, `calcular_imposto`, `calcular_preco_final` |
| **03** | Crédito e imposto com retorno antecipado | Crédito e IRPF | Retorno antecipado (*guard clauses*) e tabela progressiva | `validar_operacao_credito`, `calcular_irpf