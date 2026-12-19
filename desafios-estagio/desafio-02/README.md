# 📊 Portfólio de Produtos por Time: Dashboards em Power BI

Projeto de análise de dados desenvolvido durante estágio em uma grande instituição financeira brasileira: **dashboards em Power BI para 7 times**, que funcionam como um **portfólio dos produtos e iniciativas de cada área**, apresentando para a gestão o que cada time entrega e quais resultados alcança.

> ⚠️ **Aviso sobre os dados:** este projeto foi anonimizado. Todos os números, nomes, temas e identidade visual exibidos nas imagens são **fictícios**, gerados aleatoriamente. Por questões de confidencialidade, não é possível divulgar dados da empresa, e nenhum valor aqui representa uma instituição real. Os dados fictícios preservam apenas a **estrutura** e a **lógica analítica** dos originais.

---

## Visão geral

<!-- Cole aqui a imagem de capa -->
<img width="1280" height="720" alt="Capa · Portfólio de Produtos por Time" src="https://github.com/user-attachments/assets/d48bc68f-fb0c-4440-8e91-a650e865420f" />

---

## Design no Figma

Os layouts dos dashboards foram prototipados no Figma antes da implementação no Power BI, para alinhar a estrutura e a hierarquia visual antes de construir.

**[Ver os protótipos no Figma]([https://www.figma.com/design/2m7NKQlGlldvt7DYAM8HLV/Prot%C3%B3tipos-de-Dashboards---Projetos?node-id=84-48&t=glIFtJzYVcYR2p8P-1](https://www.figma.com/design/2m7NKQlGlldvt7DYAM8HLV/Prot%C3%B3tipos-de-Dashboards---Projetos?node-id=113-1047&t=wmtl1QRfAG08TwGT-1))**

> 🎨 **Sobre as imagens:** os gráficos exibidos nos prints foram gerados com a **IA do Figma**, seguindo a estrutura e a lógica dos dashboards originais, mas com **dados e visuais fictícios**. Dessa forma, nenhum dado real nem a identidade visual da empresa são divulgados. Os **protótipos de layout (fundos, estrutura e hierarquia visual)** foram **criados por mim** e podem ser vistos no mesmo [link do Figma](https://www.figma.com/design/2m7NKQlGlldvt7DYAM8HLV/Prot%C3%B3tipos-de-Dashboards---Projetos?node-id=113-1047&t=wmtl1QRfAG08TwGT-1).
<!-- Cole aqui um print do protótipo -->
<img width="1280" height="720" alt="pagina1-colabbs" src="https://github.com/user-attachments/assets/8151d63f-10a6-4c1f-878f-9b536b57238a" />

---

## Desafio

Cada time da área de tecnologia tem produtos, serviços ou iniciativas diferentes, com **dados em formatos e origens diferentes**. O desafio foi criar, para cada time, um dashboard que:

- apresentasse seus produtos e resultados de forma clara para a gestão;
- respondesse às perguntas de negócio específicas daquele time;
- partisse dos dados que o time já tinha, sem exigir novos sistemas;
- seguisse um padrão de qualidade e de design comum, mantendo a identidade de cada área.

---

## Projetos

| # | Time (anonimizado) | Fonte de dados | Tratamento | O que o dashboard mostra |
|---|--------------------|----------------|------------|--------------------------|
| 1 | Eventos do espaço | Microsoft Bookings (3 arquivos TSV) | Python (consolidação em um único CSV) | Volume de eventos, ocupação e distribuição por área |
| 2 | NPS do espaço | Planilha Excel | Medidas DAX | Evolução do NPS e comparativos entre períodos |
| 3 | Soluções tecnológicas | Arquivos JSON exportados do banco de dados | Python / Power Query | Ativações, eventos e soluções do time |
| 4 | Produto digital A (site) | Google Analytics 4 e Excel | Power Query + DAX | Página de engajamento e página de consultorias |
| 5 | Produto digital B (site) | Google Analytics 4 e Excel | Power Query + DAX | Página de engajamento e página do radar de tendências tecnológicas |
| 6 | Produtos registrados | Planilha Excel | Power Query + DAX | Status, tipo e quantidade de produtos por ano |
| 7 | Iniciativas mapeadas | Planilha Excel | Power Query + DAX | Iniciativas elegíveis, quantidade por ano e valor estimado de benefício |

### 1. Eventos do espaço
Os dados vieram do Microsoft Bookings, exportados em três arquivos TSV. Um script em Python consolidou os arquivos em um único CSV, tratando o conteúdo das reservas. Houve uma regra de negócio importante: algumas reservas feitas no mesmo dia, com o mesmo nome de evento e horários próximos, eram **o mesmo evento dividido em várias reservas**, e precisaram ser deduplicadas para não inflar a contagem.
<img width="1280" height="720" alt="pagina1 (1)" src="https://github.com/user-attachments/assets/e341b8fe-bfcd-493a-be83-efe2d2129f01" />
<img width="1280" height="720" alt="pagina2 (1)" src="https://github.com/user-attachments/assets/e8508171-8e0a-4f4e-ac4d-fa30f6ce19b3" />


### 2. NPS do espaço
Construído a partir de uma planilha de respostas de pesquisa. As medidas DAX calculam o NPS e permitem comparar períodos, mesmo com poucas respostas em alguns deles.
<img width="1280" height="720" alt="pagina3" src="https://github.com/user-attachments/assets/0be28900-26b5-41cc-8cb0-d6af769ca1fb" />


### 3. Soluções tecnológicas
Time que cria soluções tecnológicas. Os dados foram baixados em JSON do banco de dados e organizados em tabelas de ativações, eventos e soluções, relacionadas entre si no modelo.
<img width="1280" height="720" alt="página4 (2)" src="https://github.com/user-attachments/assets/0857c3ce-1d8a-44d3-b9f0-9bcd84b431fb" />
<img width="1280" height="720" alt="página5" src="https://github.com/user-attachments/assets/9628b806-975b-4fcf-ac9f-c4b68b0c76cf" />


### 4 e 5. Produtos digitais (sites)
Dois times com produtos digitais, cada um com **dois dashboards**:
- **Engajamento:** audiência, consumo de conteúdo e canais de aquisição, com dados do Google Analytics 4.
- **Consultorias** (produto A) e **radar de tendências tecnológicas** (produto B): dados de planilhas Excel sobre o que cada time mapeia e entrega.
<img width="1280" height="720" alt="pagina6" src="https://github.com/user-attachments/assets/499840b0-2fb4-4c6b-991e-3632de13cdf1" />
<img width="1280" height="720" alt="pagina7" src="https://github.com/user-attachments/assets/d5af7317-d588-43d7-8462-243786957bbe" />
<img width="1280" height="720" alt="pagina8" src="https://github.com/user-attachments/assets/7cd6ab13-db80-4f42-a2d1-fe3851010b4c" />
<img width="1280" height="720" alt="pagina9" src="https://github.com/user-attachments/assets/864f6c3c-0037-43c4-bd86-a2f19f0baad0" />


### 6. Produtos registrados
Visão do portfólio de produtos: status, tipo e quantidade por ano, a partir de uma planilha Excel.
<img width="1280" height="720" alt="pagina10" src="https://github.com/user-attachments/assets/b4021f88-0e73-457c-8b6f-58fad5503482" />


### 7. Iniciativas mapeadas
Iniciativas mapeadas e elegíveis, quantidade por ano e valor estimado de benefício associado, também a partir de planilha Excel.
<img width="1280" height="720" alt="pagina11" src="https://github.com/user-attachments/assets/1edf9c14-1cf0-40b7-bf41-f6d560a57629" />


---

## O que foi feito

- Extração de dados de fontes distintas (Microsoft Bookings, Google Analytics 4, banco de dados em JSON e Excel).
- Tratamento e consolidação em **Python (pandas)** e **Power Query**.
- Modelagem no Power BI em **esquema estrela**, com tabelas de dimensões e relacionamentos.
- Criação de **medidas DAX** reutilizáveis (volumes, taxas, comparativos entre períodos, NPS).
- Prototipação dos layouts no **Figma** e implementação no Power BI, com *slicers* e navegação entre páginas.
- Trabalho em ciclo **ágil (Scrum)**, com entregas incrementais e validação com os times.

---

## Principais aprendizados

- Padronizar dados vindos de formatos muito diferentes (TSV, JSON, Excel, GA4).
- Traduzir regras de negócio em lógica de dados (como a deduplicação de reservas).
- Definir o que mostrar para cada público: o mesmo padrão visual, mas perguntas de negócio diferentes por time.
- Modelagem em esquema estrela e medidas DAX que funcionam com filtros e comparativos.
- Design de dashboards para uma audiência executiva, com foco em clareza.

---

## Projetos relacionados

- [Análise de Engajamento e Métrica de Aprendizado (WAL)](COLE_AQUI_O_LINK_DO_REPOSITORIO): outro desafio do estágio, com a definição de uma North Star Metric.

---

## Ferramentas

`Power BI` · `DAX` · `Power Query` · `Python (pandas)` · `Google Analytics 4` · `Figma` · `Excel/CSV/JSON` · `Git` · `Scrum`

## Competências demonstradas

Modelagem de dados · DAX · ETL com Python · Integração de múltiplas fontes · Design de dashboards · Visualização de dados · Comunicação com a gestão · Trabalho em metodologia ágil

---

## Autora

**Gabriela** · Ciência da Computação (CEUB) · Análise de dados
[LinkedIn]((https://www.linkedin.com/in/gabrielamoraesludwig)) · [Portfólio](https://preview--analytics-crafted-profile.lovable.app/)
