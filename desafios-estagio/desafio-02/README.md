# 📊 Portfólio de Dashboards Multi-Times

Projeto de análise de dados desenvolvido durante estágio em uma grande instituição
financeira brasileira: **8 dashboards em Power BI**, um para cada time, que
funcionam como um portfólio dos produtos e iniciativas de cada área.

> ⚠️ **Aviso:** Todos os dados, nomes e visuais deste repositório são **fictícios/anonimizados**.
> Nenhuma informação, identidade visual ou dado real da empresa foi publicado.
> Os dados sintéticos preservam apenas a **estrutura** e a **lógica analítica** dos originais.

## 🎯 Desafio
Criar, para cada time, um dashboard que apresentasse seus produtos, resultados
e indicadores de forma clara para a gestão, cada um com seu contexto, fonte de dados e perguntas de negócio.

## 🧩 Visão geral dos projetos

| # | Projeto | Fonte de dados | Tratamento | Destaques |
|---|---------|----------------|------------|-----------|
| 1 | Eventos do espaço | Microsoft Bookings (3 arquivos TSV) | Python (consolidação em um CSV) | Volume de eventos, ocupação, deduplicação de reservas |
| 2 | NPS do espaço | Excel | DAX | Evolução do NPS, comparativos antes/depois |
| 3 | Soluções tecnológicas | JSON (banco de dados) | Python / Power Query | Ativações, eventos e soluções |
| 4 | Produto digital A (site) | Google Analytics / Excel | Power Query + DAX | Dash de engajamento + dash de consultorias |
| 5 | Produto digital B (site) | Google Analytics / Excel | Power Query + DAX | Dash de engajamento + radar de tendências tecnológicas |
| 6 | Produtos registrados | Excel | Power Query + DAX | Status, tipo e quantidade por ano |
| 7 | Iniciativas mapeadas | Excel | Power Query + DAX | Elegibilidade, quantidade por ano e valor estimado de benefício |

## 🛠️ Tecnologias
Python (pandas), Power BI, DAX, Power Query, Google Analytics (GA4), Excel, JSON/TSV/CSV, Git, Scrum

## 🔄 Fluxo de dados
Fonte (Bookings / GA4 / JSON / Excel) → Tratamento (Python / Power Query) → Modelo de dados (esquema estrela) → Medidas DAX → Dashboard

## 🖼️ Prévia
![Dashboard eventos]
(<img width="1280" height="720" alt="pagina1 (1)" src="https://github.com/user-attachments/assets/60942fb1-ed8b-49b9-99fa-13d309870ca2" />
)
![Dashboard engajamento]
(<img width="1280" height="720" alt="pagina8" src="https://github.com/user-attachments/assets/064269fa-8ea8-4d8b-8f19-d288b0ca0bf7" />
)

## 💡 Principais aprendizados
- Padronizar dados vindos de fontes muito diferentes (TSV, JSON, Excel, GA4)
- Regras de negócio na contagem (ex.: reservas fragmentadas que representam um único evento)
- Modelagem em esquema estrela e medidas DAX reutilizáveis
- Design de dashboards para públicos executivos, com foco em clareza
- Trabalho em ciclo ágil, com entregas incrementais e feedback dos times

## 📁 Estrutura do repositório
(descreva as pastas)

## 👩‍💻 Autora
**Gabriela** · Ciência da Computação (CEUB) · Análise de dados
[LinkedIn](#) · [Portfólio](#)
