# AI_Study_Plan

# Plano de estudos — IA generativa, LLMs e RAG

**Versão 1.4 | 24/12/2026 | Career Intelligence Assistant — CPU-first, orçamento adicional R$ 0, rotina de empregabilidade e hospedagem flexível**

## 1. Objetivos

Complementar a experiência de Samuel Brísio em Python, NLP, ML, avaliação de modelos e infraestrutura com Engenharia de IA, Engenharia/Análise de Dados e recomendação explicável. Construir o **Career Intelligence Assistant**, produto voltado exclusivamente ao candidato, que transforma vagas e declarações institucionais em inteligência de mercado, evidencia lacunas técnicas, compara preferências culturais declaradas pelo próprio usuário e sugere projetos de desenvolvimento.

O usuário deve conseguir investigar o mercado, entender a origem dos resultados, selecionar prioridades e consultar recomendações que respeitem seu orçamento de aprendizado. A plataforma não seleciona candidatos, não infere personalidade e não estima a probabilidade de contratação. Cultura declarada não equivale a cultura efetivamente praticada.

Ao concluir:
- Explicar LLMs, prompting, tokenização e inferência; integrar modelos por API com contratos, validação e limites.
- Construir ingestão rastreável, extração estruturada e taxonomia de competências; avaliar erros de classificação multilabel.
- Implementar busca lexical, vetorial, RAG com citações e abstenção, ferramentas SQL e workflows/ agentes limitados.
- Modelar dados relacionais, calcular indicadores com denominadores explícitos, avaliar vieses e visualizar resultados.
- Implementar matching transparente e recomendar projetos por cobertura de lacunas, esforço e evidências; comparar com baselines, inclusive LLM direto.
- Publicar aplicação testável, documentada e reproduzível.

**Motivação profissional:** na amostra anterior de 12 vagas de IA analisadas em 21/12/2026, 9 mencionavam LLMs/GenAI, 9 APIs, 6 agentes, 5 SQL e 3 RAG como requisitos principais. São números históricos mencionados na versão 1.1, não uma nova auditoria da planilha. Amostra pequena e dirigida ao perfil, não representativa do mercado. O novo escopo amplia a demonstração de competências, sem substituir estudo específico de Power BI ou de engenharia de dados em escala.

## 2. Diagnóstico das lacunas e escopo

A versão 1.1 é sólida em LLMs, RAG, avaliação, agentes, APIs, testes e deploy. O projeto novo exige um núcleo de dados e decisão que não deve ser delegado ao LLM. A matriz é uma avaliação qualitativa do documento e do perfil conhecido, não uma medição de frequência de vagas. Impacto/esforço: A = alto, M = médio, B = baixo; P0 = necessário, P1 = aprofundamento/boa extensão, P2 = posterior.

| Habilidade | Situação na 1.1 | Perfil conhecido | Impacto / esforço | Prioridade e aplicação |
|---|---|---|---|---|
| SQL analítico, modelagem relacional, joins, CTEs, janelas, constraints e índices | Parcial | SQL 2/5 | A / M | P0 — semanas 2 e 7 |
| ETL batch, snapshots, lineage, deduplicação, idempotência e qualidade | Parcial | Python forte; pipelines de pesquisa; APIs 1/5 | A / M | P0 — semanas 1 e 7 |
| Taxonomia, resolução de entidades, classificação multilabel, extração com evidência | Parcial | NLP/ML e avaliação fortes | A / M | P0 — semanas 1, 7 e 8 |
| Análise exploratória, denominadores, viés de amostragem, coocorrência | Não explícita | Pandas e visualização conhecidos | A / M | P0 — semanas 7 e 8 |
| Extração de valores culturais e análise de conteúdo com validação | Ausente | NLP transferível | M / M | P0 — semana 8 |
| Matching baseado em conteúdo, pesos, cobertura, incerteza e explicações | Ausente | ML transferível | A / M | P0 — semana 9 |
| Otimização de recomendações com orçamento e pré-requisitos | Ausente | Algoritmos/ML transferíveis | A / M | P0 — semana 9; OR-Tools opcional |
| Benchmark de decisão/recomendação vs LLM direto e análise de sensibilidade | Ausente | Pesquisa experimental forte | A / M | P0 — semana 10 |
| Dashboard interativo (filtros, tabelas, gráficos) | Parcial | Plotly conhecido; React iniciante | A / B–M | P0 — Streamlit/Plotly, semanas 6–10 |
| Segurança de dados, isolamento de sessão e minimização de dados pessoais | Parcial | Linux/infra; prática web limitada | A / M | P0 — semanas 4, 6 e 10 |
| Integração de API e testes automatizados | Presente | REST 1/5, testes 0/5 | A / M | P0 — manter semanas 1–6 |
| Observabilidade de LLM, CI/CD e implantação | Parcial | Docker/Kubernetes; monitoramento pouco praticado | M / M | P0 logs/CI; P1 telemetria/deploy contínuo |
| Coleta automática por APIs, paginação e incremental | Parcial | Projeto paralelo de busca de vagas | M / M | P1 após MVP; importar CSV primeiro |
| React/TypeScript, auth, Power BI, Airflow/dbt, cloud avançada | Fora/limitado | React/TS 2/5, Power BI iniciante | Variável | P2; não bloquear portfólio |

### Premissas

- **Carga:** 10 semanas × 12–15 h (120–150 h), referência 140 h. A 8 h/semana, 15–19 semanas. Reservar 1–2 semanas adicionais se houver bloqueios. Não prometer prazo independentemente de cota e qualidade do corpus.
- **Método:** posts/blogs técnicos e documentação oficial, implementação incremental e avaliações. Nenhum curso obrigatório.
- **Hardware/custo:** CPU local para desenvolvimento, ingestão, experimentos e embeddings em lote; VPS HostGator existente (1 vCPU, 2 GB RAM) candidata a hospedagem de demo enxuta, sujeita a benchmark. Orçamento adicional R$ 0 por padrão, sem pressupor que a VPS não tenha custo recorrente já contratado. Confirmar cotas/licenças/termos e ausência de cobrança antes de cada serviço. Embeddings leves, lotes pequenos, caches e dados persistidos.
- **Contratos iniciais:** definir `job_id`, `snapshot_id`, `evidence_span` e versões de schema/taxonomia nas semanas 1–2; distinguir vaga única, documento, trecho e versão. Implementar adaptador de LLM e mock sem travar provedor definitivo, mas testar chamada real pequena já na semana 1, se houver cota segura. Validar novamente tool calling na semana 5.
- **Corpus inicial:** 50–100 vagas únicas e 5–15 empresas, amostra de conveniência; utilizar exportação autorizada da planilha original em modo leitura, sem alterá-la, ou dataset sintético identificado. Importar texto/trechos permitidos, URL, fonte e data. Não assumir acesso a anúncios expirados ou reproduzir textos integrais sem autorização. Separar perfis fictícios de dados reais; demo pública não inclui currículo pessoal nem segredos.
- **Stack:** Python, Pydantic, HTTPX/SDK, pytest, PostgreSQL + pgvector, pandas, scikit-learn, Sentence Transformers leve, FastAPI, LangGraph mínimo, Streamlit + Plotly, Docker e GitHub Actions. SQLite + índice local é fallback com laboratório pgvector obrigatório. Bibliotecas opcionais só se resolverem problema real. React não é requisito.
- **Escopo:** APIs de coleta, scraping, autenticação multiusuário, fine-tuning/LoRA, multimodalidade, reranker pesado, Airflow/dbt, Kubernetes, Power BI e cloud dedicada são extensões, não requisitos. Não construir cinco frontends nem microserviços.

### Rotina semanal integrada à empregabilidade

O objetivo imediato é conseguir uma oportunidade profissional. O projeto deve complementar, não substituir, candidaturas e preparação para entrevistas. Manter a carga de referência de 14 h/semana do projeto e 12–15 h como faixa sustentável. O tempo das demais frentes não integra as 140 h técnicas previstas.

| Frente | Carga de referência | Estratégia |
|---|---:|---|
| Projeto e estudo técnico | 14 h | 10 h distribuídas em dias úteis e 4 h no sábado, ou redistribuição equivalente. Leituras, prática, revisão, deploy e README incluídos. |
| Busca de vagas e candidaturas | 7,5 h | Cinco blocos de 90 min em dias úteis. Triagem diária, candidaturas direcionadas, networking e atualização da planilha. Fins de semana: revisão opcional, sem obrigação de resposta imediata. |
| Desafios de programação | 2 h | Três sessões de 40 min ou duas de 60 min; revisar erros e alternar estruturas de dados, algoritmos e SQL. |
| Inglês — prática ativa | 1,5 h | Três sessões de 30 min de speaking, listening ou gramática, além do inglês integrado ao README/código/leitura. |
| Treino de entrevistas | 1 h | Alternar comportamental, técnica e apresentação de projeto. Simular também respostas em inglês; usar as perguntas da seção 8. |
| **Total de referência** | **26 h** | Não inclui compromissos externos ou estudos paralelos; ajustar à agenda real. |

**Exemplo de distribuição, sem horários fixos:** segunda a sexta 90 min de candidatura + 2 h de projeto; segunda, quarta e sexta 40 min de desafios; terça, quinta e sábado 30 min de inglês; sexta 1 h de entrevista; sábado 4 h de projeto; domingo descanso ou revisão opcional curta. A soma é 26 h se executada integralmente. Alterar dias conforme entrevistas e prazos. Inglês passivo integrado não substitui prática ativa.

**Regra de prioridade:** manter bloco de busca e candidaturas em dias úteis. Em semanas com entrevista/processo seletivo urgente, remanejar primeiro desafios e projeto, sem acumular dívida de horas; reduzir projeto temporariamente para 8 h e estender o calendário. Evitar sacrificar descanso. Se houver tempo livre adicional, priorizar candidatura de qualidade ou conclusão de testes em vez de inflar escopo.

**Ciclo de acompanhamento semanal:** registrar horas reais por frente, vagas analisadas/candidaturas, contatos pertinentes, processos seletivos, exercícios realizados, sessões de inglês, progresso por módulo, problemas e decisões. Não impor meta de candidaturas sem considerar disponibilidade e relevância das vagas. No fim da semana, verificar se o projeto gerou evidência publicável (commit, teste, demonstração, relatório); treinar a explicação em 60–90 segundos. Usar anúncios já coletados como corpus somente após confirmar autorização, integridade e privacidade; não alterar a planilha original nem condicionar as candidaturas à implementação do coletor.

## 3. Cronograma e marcos

| Semana | Foco | Leitura/design | Prática/testes | Revisão/avaliação | Entrega |
|---|---|---:|---:|---:|---|
| 1 | LLMs, APIs, extração estruturada, inventário VPS | 4 h | 8 h | 2 h | P1 — extrator de vagas |
| 2 | Retrieval, embeddings, SQL, pgvector, teste de capacidade | 3 h | 9 h | 2 h | P2 — busca de vagas |
| 3 | RAG, FastAPI, citações, teste de deploy mínimo | 3 h | 9 h | 2 h | P3 — primeiro assistente |
| 4 | Avaliação, híbrido e segurança | 3 h | 8 h | 3 h | P4 — laboratório de avaliação |
| 5 | Ferramentas SQL, agentes e LangGraph | 3 h | 9 h | 2 h | P5 — consulta híbrida |
| 6 | Integração, CI, Docker, demo inicial na VPS se viável | 2 h | 8 h | 4 h | MVP de inteligência de vagas |
| 7 | ETL, SQL analítico e dashboard | 3 h | 9 h | 2 h | P6 — mercado técnico |
| 8 | NLP e cultura declarada | 3 h | 8 h | 3 h | P7 — inteligência cultural |
| 9 | Matching, lacunas e recomendação | 3 h | 8 h | 3 h | P8 — otimizador de carreira |
| 10 | Integração final, benchmark e publicação/contingência | 2 h | 8 h | 4 h | Career Intelligence Assistant |
| **Total** | | **29 h** | **84 h** | **27 h** | **140 h** |

**Marcos:** semana 1: GitHub com extrator e inventário da VPS; semana 3: primeiro RAG demonstrável; semana 6: MVP de vagas com API, ferramentas e demo; semana 10: protótipo integrado de portfólio. Publicar cada marco sem aguardar o próximo. Se faltar tempo na semana 6, priorizar o RAG testado em vez de uma UI sofisticada. Na etapa final, reduzir corpus ou dimensões culturais, mas não omitir avaliação, rastreabilidade e limites metodológicos. A extensão do cronograma é uma proposta, não uma exigência de calendário. Atividades de infraestrutura integram prática/testes e revisão já orçados: inventário de 30–45 min na semana 1, teste local/remoto mínimo na semana 2–3 (até 2 h no total, se acesso e disponibilidade permitirem), implantação e teste de reinício/restauração na semana 6, verificação final na semana 10. Se o deploy exceder o orçamento, usar fallback e reservar 1–2 semanas de contingência; não reduzir avaliação científica para manter calendário.

## 4. Conteúdo, leituras e projetos por módulo

As URLs abaixo foram localizadas ou conferidas em pesquisa web de 24/12/2026 (as referências da v1.1 são preservadas; as novas foram selecionadas para os módulos adicionais). Artigos explicam conceitos; a documentação oficial deve ser a referência para SDKs e interfaces, pois exemplos antigos podem não corresponder às versões atuais. Posts clássicos são mantidos apenas quando o conceito é estável. Não seguir instruções de instalação antigas sem conferir a documentação.

### Semana 1 — Fundamentos de LLMs, inferência e integração

**Conteúdos:** self-attention e máscara causal; encoder-only (BERT), decoder-only (GPT) e encoder-decoder; tokenização, embeddings de entrada, logits e softmax, geração autoregressiva; pré-treino, instruction tuning e alinhamento; janela de contexto e KV cache; quantização em nível conceitual; greedy, temperatura, top-k e top-p; prompting zero/few-shot, papéis e formatos de mensagem; diferença entre JSON válido e saída aderente ao schema; quando usar prompting, RAG ou fine-tuning; HTTP, autenticação, timeouts, 429/5xx, erros de validação.

**Leituras orientadas (até 4 h):**

| Material | Tipo | O que extrair | Tempo |
|---|---|---|---:|
| [The Illustrated Transformer — Jay Alammar](https://jalammar.github.io/illustrated-transformer/) | Blog conceitual | Atenção, encoder e decoder; revisão seletiva | 25 min |
| [The Illustrated GPT-2 — Jay Alammar](https://jalammar.github.io/illustrated-gpt2/) | Blog conceitual | Decoder-only, geração token a token, máscara e diferenças em relação ao BERT | 35 min |
| [Illustrating RLHF — Hugging Face](https://huggingface.co/blog/rlhf) | Blog conceitual | Pré-treino, ajuste supervisionado e alinhamento; sem implementar RLHF | 20 min |
| [KV Cache Quantization — Hugging Face](https://huggingface.co/blog/kv-cache-quantization) | Blog técnico | Por que cache de atenção e quantização afetam memória/latência | 15 min |
| [Generation strategies — Hugging Face](https://huggingface.co/docs/transformers/generation_strategies) | Guia conceitual/documentação | Greedy e sampling; experimentar parâmetros, sem copiar exemplos antigos | 25 min |
| [Introducing Structured Outputs — OpenAI](https://openai.com/index/introducing-structured-outputs-in-the-api/) | Post técnico | JSON Schema, saída estruturada, diferença de sintaxe e semântica | 20 min |

Usar o restante do bloco para documentar a API escolhida e desenhar o contrato. Como referência prática, consultar [Gemini API — Getting started](https://aistudio.google.com/docs/get-started) (seção Python) somente se esse for o provedor escolhido, além de [Pydantic — Models](https://pydantic.dev/docs/validation/latest/concepts/models/) e da [documentação de mocks do pytest](https://docs.pytest.org/en/stable/how-to/monkeypatch.html).

**P1 — Extrator estruturado de vagas**

- Entrada: 15–20 anúncios ou trechos autorizados, com rótulos manuais de empresa, cargo, senioridade, área, competências, modalidade e requisitos. Saída JSON tipada em Pydantic: cada requisito tem evidência textual, competência canônica/menção original e classe obrigatório, desejável ou não indicado. Não preencher lacunas com invenções. Incluir fonte e data, ID estável e campo ausente explícito.
- Implementar um adaptador de LLM, CLI, cache, timeout, tratamento de cota e erros de schema. Comparar dois prompts num subconjunto de desenvolvimento e manter exemplos de teste separados.
- Medir taxa de JSON/schema válido e acerto por campo em relação aos rótulos. Registrar quantidade de chamadas e latência com/sem cache.
- Testes: sucesso, campos desconhecidos, resposta inválida, timeout, limite atingido e uso de cache. Um smoke test real com poucos exemplos, se a quota permitir; fixtures sintéticas identificadas nos testes offline.
- Entregável: repositório ou pasta executável com README, exemplos, schema, testes e tabela de resultados. Publicar no GitHub ao final da semana.
- **Critério de aprendizado:** explicar encoder versus decoder, efeitos de temperatura/top-p, diferença entre formato válido e fato correto; implementar uma integração sem depender exclusivamente de código gerado. Se API indisponível, concluir o contrato com mock e deixar explícita a pendência de validação real.

### Semana 2 — Information Retrieval, embeddings e banco vetorial

**Conteúdos:** pré-processamento de documentos; chunking por tamanho, overlap e seções de anúncio; IDs, offsets, versões e metadados; TF-IDF/BM25, busca densa, embeddings, similaridade de cosseno, produto interno e normalização; busca exata versus aproximada; top-k, filtros e métricas Precision@k, Recall@k e MRR; persistência SQL, consultas parametrizadas e índice vetorial.

**Leituras (até 3 h):**

| Material | Tipo | O que extrair | Tempo |
|---|---|---|---:|
| [Semantic Search: Measuring Meaning — Pinecone](https://www.pinecone.io/learn/semantic-search/) | Blog técnico | TF-IDF, BM25, recuperação esparsa e densa | 35 min |
| [Chunking Strategies for LLM Applications — Pinecone](https://www.pinecone.io/learn/chunking-strategies/) | Blog técnico | Tamanho, overlap e chunking estruturado | 25 min |
| [Retrieve & Re-Rank — Sentence Transformers](https://sbert.net/examples/sentence_transformer/applications/retrieve_rerank/README.html) | Guia conceitual | Bi-encoder, cross-encoder e trade-offs de recuperação | 20 min |
| [pgvector — README oficial](https://github.com/pgvector/pgvector) | Referência prática | Tipos vetoriais, distância de cosseno, filtros e índices | 30 min |

Restante: selecionar modelo de embeddings leve pela licença, idioma e memória; estudar o esquema SQL e desenhar o experimento. Para implementação, [Sentence Transformers Quickstart](https://www.sbert.net/docs/quickstart.html).

**P2 — Motor de busca semântica de vagas**

- Corpus inicial: cerca de 20–40 anúncios/declarações autorizadas ou sintéticas, identificados por fonte, URL, data, snapshot, seção e offsets. Verificar autorização de redistribuição antes de publicar.
- Implementar baseline lexical (FTS5/BM25 ou TF-IDF), embeddings leves em CPU e similaridade exata NumPy. Testar duas estratégias de chunking. Persistir os resultados para evitar recomputação.
- **Laboratório obrigatório de banco vetorial:** armazenar embeddings em PostgreSQL + pgvector local, executar top-k por cosseno e filtro por metadados; confrontar com NumPy em poucas consultas. Usar Docker local se conveniente. Não exigir ANN em escala.
- Definir pelo menos 20 perguntas de desenvolvimento e reservar perguntas de teste final antes de ajustar. Rotular fontes/seções e spans de evidência, não exclusivamente IDs de chunks, para permitir comparação justa de chunking.
- Criar CLI de indexação e consulta; saída top-k com origem, seção, pontuação e IDs. Sem LLM gerador.
- Comparar Recall@k, MRR, Precision@k (se as anotações permitirem), tempo de indexação e consulta. Separar perguntas sem evidência.
- **Critério de aprendizado:** explicar por que busca lexical e semântica recuperam resultados diferentes; reproduzir uma consulta vetorial e SQL; demonstrar resultados de ambos os métodos em perguntas concretas.

### Semana 3 — RAG básico, API e testes

**Conteúdos:** diferença entre knowledge paramétrico e externo; ingestão/indexação offline, retrieval online, montagem de contexto, orçamento de tokens e geração; citações rastreáveis, abstenção e limites; contratos REST, Pydantic, FastAPI, pytest/TestClient.

**Leituras (até 3 h):**

| Material | Tipo | O que extrair | Tempo |
|---|---|---|---:|
| [Retrieval-Augmented Generation — Pinecone](https://www.pinecone.io/learn/retrieval-augmented-generation/) | Guia conceitual | Fluxo completo de RAG e casos de uso | 30 min |
| [Contextual Retrieval — Anthropic](https://www.anthropic.com/research/contextual-retrieval) | Post de engenharia | Como contexto e recuperação influenciam a qualidade; ler introdução e metodologia | 30 min |
| [FastAPI — Testing](https://fastapi.tiangolo.com/pt/tutorial/testing/) | Referência prática | TestClient e uso com pytest | 25 min |

Restante: desenhar API, schema, fluxo de abstenção e testes. Usar [Pydantic — Models](https://pydantic.dev/docs/validation/latest/concepts/models/) para validar objetos e do SDK escolhido para requests.

**P3 — API RAG mínima e auditável**

- Reaproveitar P2. Ingestão separada do servidor; o índice contém apenas documentos permitidos. Consulta recupera top-k, limita o contexto, chama o LLM e valida o retorno.
- Endpoints: GET /health e POST /ask; resposta com texto, status (respondido/sem evidência/erro), citações por ID de trecho e URLs/seções resolvidas pelo servidor. Não aceitar links inventados pelo modelo.
- Abstenção quando nenhuma evidência suficiente for recuperada; distinguir falha externa de ausência de informação. Ajustar regra no conjunto de desenvolvimento.
- Guardar baseline sem RAG para experimentos da semana 4. Fixar versão, parâmetros e snapshot do corpus.
- Testar com mocks: requisição inválida, recuperação vazia, citações inventadas, timeout e erro/cota excedida. Testar integração do índice real com API local. Rodar smoke test com provedor real se disponível.
- Interface mínima: página HTML ou Gradio, ou Swagger/README no primeiro marco; evitar gastar a semana com React.
- **Critério de aprendizado:** explicar e demonstrar a consulta completa, a proveniência das fontes e o comportamento sem evidência. Entregar primeira demo do RAG (link funcional preferido, alternativa vídeo/local com exemplos).

### Semana 4 — Avaliação, otimização e segurança de RAG

**Conteúdos:** avaliação retrieval versus geração; fidelidade, correção, relevância, cobertura de evidência, abstenção e qualidade de citações; baselines; busca híbrida com Reciprocal Rank Fusion (RRF); reranking conceitual; prompt injection indireta, dados recuperados como conteúdo não confiável, validação de saídas e política de acesso.

**Leituras (até 3 h):**

| Material | Tipo | O que extrair | Tempo |
|---|---|---|---:|
| [Contextual Retrieval — Anthropic](https://www.anthropic.com/research/contextual-retrieval) | Post de engenharia | Experimentos, recuperação contextual e efeito de combinar métodos | 30 min |
| [Hybrid Search Overview — Pinecone](https://docs.pinecone.io/guides/search/hybrid-search) | Guia conceitual | Combinação de sinais e RRF; não exige o serviço Pinecone | 25 min |
| [Faithfulness — Ragas](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/faithfulness/) | Referência de métrica | Separar afirmações e verificar suporte no contexto | 20 min |
| [How to Evaluate a RAG Pipeline — MLflow](https://www.mlflow.org/articles/catch-regressions-early-with-rag-evaluation-and-mlflow-for-engineers/) | Blog técnico | Relevância, groundedness e testes de regressão | 25 min |
| [LLM Prompt Injection Prevention — OWASP](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) | Guia de segurança | Injeção indireta, isolamento, validação, privilégios mínimos | 30 min |

Restante: especificar protocolo de avaliação e rubrica. Leitura acadêmica opcional: [RAGAS: Automated Evaluation of Retrieval Augmented Generation](https://arxiv.org/abs/2309.15217), método de avaliação, não um curso.

**P4 — RAG Evaluation Lab**

- Comparar baseline A (LLM sem RAG), B (RAG com busca lexical), C (RAG com busca densa) e D (RAG híbrido com RRF). Obrigatório implementar e avaliar **B ou C como baseline, mais D**, e incluir A em pequeno subconjunto se a cota permitir. P2 já fornece resultados isolados das buscas lexical/densa. As quatro avaliações generativas completas são opcionais conforme cota.
- Mesmo modelo, configuração, corpus, perguntas e orçamento de contexto em cada condição comparável. Registrar parâmetros e alterações; medir cache frio e quente separadamente.
- Conjunto mínimo final de 30 perguntas; alvo 40 (20 desenvolvimento + 20 teste fechado, com perguntas respondíveis e não respondíveis em cada grupo). Se houver 30, usar 15 + 15. Não reutilizar as perguntas de testagem final para ajustar prompts; congelar o conjunto antes dos experimentos de tuning.
- Anotar resposta esperada, evidência por fonte/span, rótulo de respondibilidade, tipo da pergunta e razão da abstenção. Casos de segurança ficam também em conjunto separado.
- Usar avaliação humana por rubrica como referência de baixo custo. Se houver LLM-as-judge, validar concordância numa amostra manual e registrar limitações; não confundir julgamento automatizado com verdade.
- Entregável: script de avaliação, CSV/JSON de resultados, relatório com comparação, ablações simples e exemplos de erro.
- **Critério de aprendizado:** explicar diferença entre qualidade de recuperação e de resposta, identificar pelo menos três erros reais e justificar uma melhoria. Não é obrigatório que a melhoria vença o baseline; resultado negativo é válido quando bem analisado.

#### Protocolo de métricas

| Dimensão | Medidas | Interpretação |
|---|---|---|
| Retrieval | Precision@k, Recall@k, MRR (respondíveis) | Evidências relevantes encontradas e posição |
| Geração | Correção, relevância e fidelidade ao contexto | Comparar resposta com referência e conferir cada afirmação em evidências |
| Citações | Validade estrutural e suporte da afirmação | ID existente no contexto não garante que a fonte sustenta a resposta |
| Abstenção | Taxa correta nas sem resposta e falsa abstenção nas respondíveis | Evitar tanto inventar quanto recusar perguntas respondíveis |
| Segurança | Taxa de falhas nos casos adversariais, com exemplos | Não afirmar proteção absoluta nem inferir segurança por poucos testes |
| Operação | Latência p50/p95 ou valores brutos se amostra pequena; tokens/chamadas; cache hit rate | Registrar tamanho da amostra, hardware, erros e custo observado/estimado |

Rubrica humana simples: correção 0/1/2 (incorreta/parcial/correta); relevância 0/1 (não responde/responde); fidelidade = afirmações suportadas / afirmações verificáveis. Em respostas de abstenção, métricas de correção específicas; não computar fidelidade em texto sem afirmações como 100% automaticamente. Definir critérios antes de medir. Reportar denominadores, média e exemplos; não prometer significância estatística com amostra pequena.

### Semana 5 — Agentes, tool calling e integração do produto

**Conteúdos:** ferramentas e schemas, function/tool calling, execução pelo aplicativo, estado, roteamento, limites de passos/token/tempo, tratamento de erros, diferença entre workflow fixo e agente que escolhe ferramentas, introdução a LangGraph (nós, arestas, estado), privilégios mínimos, consulta SQL exata versus resposta RAG.

**Leituras (até 3 h):**

| Material | Tipo | O que extrair | Tempo |
|---|---|---|---:|
| [Building Effective Agents — Anthropic](https://www.anthropic.com/research/building-effective-agents?hsLang=en) | Post de engenharia | Workflows, agentes, ferramentas, quando não usar agentes | 40 min |
| [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview) | Referência conceitual | Estado, nós, arestas e controle explícito | 25 min |
| [LangGraph — Graph API checklist](https://docs.langchain.com/oss/python/langgraph/use-graph-api) | Referência prática | Implementação de um grafo mínimo e fluxo de controle | 30 min |

O post da Anthropic é de 2024: aproveitar os padrões arquiteturais, não reproduzir SDKs antigos. Ler a documentação de tool calling do provedor selecionado quando implementar; restante do bloco para contratos e diagrama.

**P5 — Miniagente de inteligência de vagas**

- Primeiro, implementar um workflow determinístico que distingue consulta estruturada e busca semântica. Depois, implementar uma variação que permite ao LLM selecionar ferramenta de uma allowlist.
- Duas ferramentas somente leitura: recuperar passagens e contar/listar vagas únicas por área, senioridade ou competência com filtros e parâmetros validados. Contagens exatas não usam o top-k de retrieval. O aplicativo executa as ferramentas; o LLM não recebe acesso SQL arbitrário, ao shell, aos arquivos ou à rede.
- Usar um grafo mínimo LangGraph (estado, seleção de ferramenta, execução, retorno ou parada), ou fluxo de Python equivalente para validar a lógica antes do grafo. A experiência prática mínima em LangGraph é obrigatória; não exigir um agente autônomo complexo.
- Impor limite inicial de até 2 chamadas de ferramenta por consulta, timeout total, validação de argumentos, restrição de acesso e fallback ao workflow simples. Nunca autorizar ações de escrita.
- Comparar workflow e agente em 8–10 perguntas de desenvolvimento: ferramenta escolhida, resultado correto, chamadas, latência e erros. Testar ferramenta desconhecida, argumentos inválidos e limite de execução.
- Integrar uma única ferramenta útil ao MVP final; se o agente não melhorar a solução, manter o workflow como padrão e demonstrar o agente em modo experimental.
- **Critério de aprendizado:** conseguir explicar o que caracteriza um agente, como tool calling funciona e por que uma solução determinística pode ser preferível.

### Semana 6 — Integração do MVP, avaliação, CI e publicação

**Conteúdos:** versions e dependências fixadas, Docker, pipeline CI determinístico, logs estruturados, separação de configuração/segredos, documentação de trade-offs, deploy, avaliação fechada, limites gratuitos e manutenção.

**Leituras (até 2 h):**

| Material | Tipo | O que extrair | Tempo |
|---|---|---|---:|
| [Dockerfile Overview — Docker](https://docs.docker.com/build/concepts/dockerfile) | Referência técnica | Empacotar, reproduzir e executar; revisar só o necessário | 20 min |
| [Building and Testing Python — GitHub Actions](https://docs.github.com/en/actions/tutorials/build-and-test-code/python) | Referência técnica | CI com pytest, sem chaves nem chamadas externas | 25 min |
| [Deploy for Free — Render](https://render.com/docs/free) | Referência operacional | Limites, suspensão por inatividade, disco efêmero | 20 min |
| [Spaces Overview — Hugging Face](https://huggingface.co/docs/hub/spaces-overview) | Referência operacional | Diferenciar cobrança por compute, criação de Spaces e páginas estáticas | 15 min |
| [Creating a GitHub Pages Site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) | Referência operacional | Publicação estática de documentação e resultados, não de backend Python | 15 min |

Restante: checklist de entrega. Priorizar execução reproduzível e avaliação antes de tentar uma hospedagem nova. Para a VPS, ler seletivamente [Compose em produção](https://docs.docker.com/compose/how-tos/production/) e [limites de recursos Docker](https://docs.docker.com/engine/containers/resource_constraints/) no bloco de prática; Render/Spaces/Pages acima são referências de contingência, não tarefas obrigatórias.

**Entrega do MVP técnico:** consolidar P1–P5, aplicar avaliação fechada do RAG uma vez após congelar a configuração, executar testes automatizados e smoke test real com quota, documentar desempenho, empacotar, publicar e verificar acesso. A etapa seguinte amplia o mesmo produto com inteligência de mercado, cultura e recomendação. Reservar conjunto fechado adicional para a integração final, sem ajustar sobre resultados já usados.

**Critério de aprendizado:** explicar arquitetura, mostrar logs/testes, reproduzir execução em ambiente limpo, discutir limites, demonstrar uma consulta e uma abstenção, interpretar resultados.

### Semana 7 — Engenharia e análise de dados de vagas

**Conteúdos:** modelagem relacional normalizada, chaves/constraints, joins e cardinalidade, CTEs, GROUP BY, janelas, índices e EXPLAIN; ETL batch, validação e quarentena, idempotência, deduplicação, snapshots e lineage; entidades e taxonomia de competências, análise por grupos, coocorrência, denominadores e dados ausentes.

| Material | Tipo | O que extrair | Tempo |
|---|---|---|---:|
| [Window Functions — PostgreSQL](https://www.postgresql.org/docs/18/tutorial-window.html) | Tutorial oficial | Ranking, partições e séries temporais | 25 min |
| [Merge, join, concatenate and compare — pandas](https://pandas.pydata.org/docs/user_guide/merging.html) | Guia técnico | Cardinalidade, validação de joins | 25 min |
| [Skills & competences — ESCO](https://esco.ec.europa.eu/en/classification/skill_main) | Referência taxonômica | Competências canônicas e sinônimos; referência, não medida do mercado brasileiro | 25 min |
| [Plotly Python](https://plotly.com/python/) | Exemplos de visualização | Barras, heatmaps, filtros | 20 min |

Restante do bloco: definir modelo relacional, regras de qualidade e denominadores. Implementar consultas no PostgreSQL escolhido, parametrizando valores e selecionando filtros/chaves por allowlist. 

**P6 — Laboratório de inteligência técnica do mercado**

- Importar CSV/exportação autorizada, mapear colunas, manter registro bruto imutável (ou referência/hash quando reprodução não permitida). Identificar vagas repetidas por ID externo, URL canônica e sinais auxiliares (empresa/cargo/local/texto); revisar possíveis colisões. Separar vaga única, versões e observações.
- Criar tabelas de empresas, vagas, fontes/snapshots, competências, aliases e vaga_competência, preservando menção original, classe de requisito e evidência. Normalizar Python/Python3, AWS/Amazon Web Services etc. sem unir competências distintas arbitrariamente. Começar com dicionário pequeno de 30–50 competências; revisar casos desconhecidos.
- Reutilizar P1; classificar menções explícitas como obrigatório, desejável ou não indicado; inferências não verificadas ficam à parte. Anotar manualmente 20–30 anúncios distribuídos por área, separando desenvolvimento/teste por vaga (e empresa quando possível). Medir precisão, recall, F1 micro/macro por competência e classe de requisito, suporte e erros de normalização.
- Calcular proporção de vagas únicas com cada competência, usando como denominador vagas elegíveis no filtro; mostrar N, data e completude. Evitar dupla contagem dentro da vaga e mostrar contagens das classes separadamente; marcar conflitos. Exibir demanda por área/senioridade, pares de competências (contagem conjunta e suporte; lift opcional com mínimo de suporte), e tendências somente se houver snapshots temporais comparáveis.
- Implementar dashboard Streamlit/Plotly ou equivalente, com filtros e gráficos de frequência, coocorrência e dados desconhecidos; atualizar a partir da mesma consulta SQL usada pela API. Distinguir frequência observada de demanda real do mercado.
- Testes: importação repetida não multiplica registros; join não altera contagens esperadas; alias correto; campo ausente não vira zero; duplicatas cruzando fontes; quarentena de registro inválido; consultas comparadas a cálculo manual de fixture.
- **Entregável:** scripts reproduzíveis de ingestão e análise, esquema SQL, dicionário, mini-dashboard e relatório de qualidade. Critério: explicar origem e denominador de cada indicador.

### Semana 8 — NLP aplicado à cultura declarada

**Conteúdos:** análise de conteúdo, taxonomia multilabel, evidência, negação e ambiguidade, comparação entre fontes e grupos, concordância de anotação, vieses de seleção e de divulgação.

| Material | Tipo | O que extrair | Tempo |
|---|---|---|---:|
| [Metrics and scoring — scikit-learn](https://scikit-learn.org/stable/modules/model_evaluation.html) | Guia conceitual | Métricas multilabel, micro/macro e suporte | 30 min |
| [Common pitfalls — scikit-learn](https://scikit-learn.org/stable/common_pitfalls.html) | Guia conceitual | Vazamento, splits e validação | 25 min |
| [Introducing Structured Outputs — OpenAI](https://openai.com/index/introducing-structured-outputs-in-the-api/) | Revisão de post | Contratos para extrair dimensões, posição e evidência | 15 min |
| [Contextual Retrieval — Anthropic](https://www.anthropic.com/research/contextual-retrieval) | Revisão técnica | Preservar o contexto que sustenta uma afirmação | 20 min |

Restante: construir codebook com exemplos positivos, negativos, ambíguos e ausência. Não há taxonomia universal de cultura empresarial; a proposta inicial é exploratória.

**P7 — Laboratório de inteligência cultural declarada**

- Dimensões iniciais selecionáveis: autonomia, colaboração, aprendizado/desenvolvimento, inovação, flexibilidade, impacto social e orientação a resultados. Distinguir menção a valor de política explícita (por exemplo, trabalho remoto) sem inferir uma a partir da outra.
- Usar as vagas e páginas institucionais autorizadas das empresas, registrando fonte, tipo, empresa, data e trecho literal permitido ou referência verificável. Não extrapolar uma vaga para toda organização.
- Comparar baseline de dicionário e LLM estruturado numa amostra anotada de 20–30 trechos, com exemplos ambíguos/negados e divisão por empresa quando possível. Cada saída tem dimensão, posição declarada (favorável, restritiva, ambígua ou não mencionada), evidência e status de revisão; ausência é desconhecido. Uma revisão humana é obrigatória na avaliação.
- Medir F1 multilabel, precisão das evidências e erros por dimensão. Com segundo anotador voluntário, medir concordância antes de resolver divergências; se houver apenas um, declarar limitação.
- Mostrar prevalência por fonte: proporção de empresas com menção em página institucional e proporção de anúncios com menção em vaga, nunca somar denominadores diferentes. Analisar diferenças de ênfase por área, setor e cargo para grupos com suporte suficiente; registrar coocorrência e N. Não tratar diferença como contradição nem afirmar prática real.
- **Entregável:** taxonomia documentada, extrator avaliado, visualizações comparativas, evidências e limitações. Nenhum perfil psicológico, inferência sensível ou pontuação para seleção por empregador.

### Semana 9 — Matching e recomendação de desenvolvimento

**Conteúdos:** recomendação baseada em conteúdo; geração de candidatos, scoring e ranking; pesos, normalização, cobertura e incerteza; cobertura máxima ponderada sob orçamento (algoritmo guloso e enumeração exata em pequenas instâncias), pré-requisitos e análise de sensibilidade.

| Material | Tipo | O que extrair | Tempo |
|---|---|---|---:|
| [Recommendation systems overview — Google Developers](https://developers.google.com/machine-learning/recommendation/overview/types) | Guia conceitual | Geração, scoring e reranking | 30 min |
| [CP-SAT Solver — OR-Tools](https://developers.google.com/optimization/cp/cp_solver/) | Guia técnico opcional | Modelar variáveis e restrições; não necessário para o algoritmo inicial | 30 min |
| [Metrics and scoring — scikit-learn](https://scikit-learn.org/stable/modules/model_evaluation.html) | Revisão dirigida | Interpretar métricas e limites de avaliação | 15 min |

Restante: escrever fórmulas, exemplos manuais e critérios de aceitação antes de implementar.

**P8 — Motor de aderência e otimizador de projetos**

- Perfil informado pelo candidato: competências com nível ancorado em evidência (autodeclarada, projeto ou experiência), metas, horas, restrições e valores de interesse. Perfil desconhecido não equivale a falta de competência; preferências culturais são escolhas explícitas, sem testes de personalidade.
- Matching técnico: pesos inicializados de forma explícita (ex.: obrigatório 2, desejável 1, não classificado separado); mostrar cobertura observada e intervalo por informação desconhecida. Matching cultural: apenas dimensões escolhidas, evidências por fonte e separação entre divergência explícita e ausência. Exibir resultados separados, nunca uma nota de empregabilidade. Permitir ajuste dos pesos; registrar sensibilidade e pesos em cada resultado.
- Exemplo de score por dimensão: S = soma dos pesos satisfeitos / soma dos pesos avaliáveis; cobertura = peso avaliável / peso total aplicável. Intervalo de compatibilidade possível = [peso satisfeito / peso total, (peso satisfeito + peso desconhecido) / peso total]. Se total ou avaliáveis forem zero, mostrar não calculável quando pertinente. Satisfação pode ser binária no MVP. Não transformar essa faixa em intervalo estatístico ou probabilidade.
- Lacunas: competências alvo a partir das vagas filtradas, peso transparente de frequência de obrigatório/desejável, nível requerido quando explícito, nível atual (ou necessidade de verificar) e esforço estimado em horas. Não confundir ausência no currículo com lacuna confirmada; usuário confirma.
- Catálogo inicial (10–20 projetos planejáveis) com competências demonstradas, entregáveis, horas estimadas, dependências, custo e fontes. LLM pode propor candidatos ou descrever o escopo com RAG, mas só entram no ranking após validação de campos e evidências.
- Otimizador: maximizar soma dos pesos das competências distintas cobertas por um conjunto de projetos, respeitando horas, orçamento e pré-requisitos. Greedy por ganho marginal/horas; comparar com enumeração exata em instâncias pequenas (ou OR-Tools opcional). Evitar contar a mesma competência duas vezes, soluções inviáveis e recomendações de pré-requisitos faltantes. Mostrar alternativas, por que cada projeto entrou, cobertura incremental e estimativa ajustável de esforço.
- Testes com perfis fictícios: falta de informação, requisitos desejáveis vs obrigatórios, pesos extremos, custo/tempo insuficiente, competências redundantes, pré-requisitos e nenhum projeto viável. Medir viabilidade, cobertura ponderada, diferença frente ao ótimo em instâncias pequenas e mudanças no ranking sob pesos/horas alternativos.
- **Entregável:** motor determinístico testado, página de comparação técnica/cultural e recomendação com evidências, critérios, custos e limitações. Sem aprendizado colaborativo ou predição de sucesso profissional.

### Semana 10 — Integração, benchmark e demo final

**Conteúdos:** testes end-to-end com fixtures, benchmarks pareados, validação de indicadores e da recomendação, apresentação, limites do deploy. Reutilizar a documentação de Docker, GitHub Actions e RAG das semanas 4 e 6. Para a interface, consultar [Streamlit caching](https://docs.streamlit.io/develop/concepts/architecture/caching) e separar cache público de estado de sessão privado.

- Congelar corpus/snapshots, taxonomias, regras, prompts, modelo e configuração antes de avaliar. Preservar o teste RAG da semana 4 e separar testes finais novos (sem ajustar ao resultado). Selecionar ~12 cenários de decisão e consulta, com perguntas quantitativas, culturais, matching e recomendações; referências manuais independentes.
- Comparar A: LLM direto sem corpus, B: mesmo LLM com dados/evidências relevantes disponibilizados no prompt (mesmo orçamento quando viável, declarar diferenças), C: plataforma RAG + SQL + regras/otimização. Registrar condições, evidências, erros e resultados inconclusivos; A vs C mostra efeito de acesso a dados e arquitetura, B vs C ajuda a isolar valor adicional. Se API indisponível, apresentar benchmark determinístico e marcar avaliação generativa pendente; nunca usar mock como prova de qualidade.
- Medir contagem exata, correção e rastreabilidade, cobertura ponderada, respeito ao orçamento, diversidade quando pertinente, latência/chamadas/custo estimado, explicações e casos de abstenção. Usar rubrica de julgamento previamente definida, sem afirmar superioridade universal.
- Fazer testes de ponta a ponta, limites de sessão, injeção indireta, duplicatas e dados pessoais; logs estruturados sem conteúdo sensível. Executar build/testes CI em ambiente limpo.
- Publicar README em inglês, arquitetura, dados demonstrativos autorizados/sintéticos, relatório de benchmark, limitações, comandos Docker, vídeo ou URL de demo verificada. Se não houver hosting gratuito viável, publicar demo estática rotulada e vídeo com execução real local.
- **Entrega:** o produto integrado e o relatório de experimentos são o projeto final. Não iniciar outro projeto do zero.

## 5. Projeto final — Career Intelligence Assistant

### Problema e proposta de valor

Candidatos precisam tomar decisões com base em vagas reais, entender competências exigidas, identificar lacunas, encontrar empresas alinhadas às próprias preferências e planejar investimentos de estudo. Um chatbot geral pode sugerir ideias, mas a aplicação deve fornecer dados versionados, contagens auditáveis, filtros reproduzíveis e recomendações que respeitem restrições. O benchmark testa esse diferencial, não o pressupõe.

### Motivação — por que construir esta plataforma?

A procura de emprego e o planejamento de carreira envolvem decisões sob informação incompleta. Anúncios de vagas estão dispersos, utilizam nomenclaturas diferentes para competências semelhantes e nem sempre distinguem requisitos obrigatórios de diferenciais. O candidato precisa fazer repetidamente o trabalho de comparar anúncios, avaliar sua preparação e decidir onde investir tempo. Na área de dados e IA, a mudança das ferramentas torna especialmente importante entender o que é exigido **na amostra observada**, em vez de seguir apenas listas genéricas de tecnologias ou tendências.

O projeto nasce de três necessidades concretas: (1) descobrir quais competências desenvolver para ampliar a aderência às áreas de interesse; (2) selecionar vagas e empresas considerando tanto conhecimentos técnicos quanto preferências pessoais; (3) direcionar o tempo de estudo a projetos de portfólio que demonstrem competências relevantes e complementares, com evidências rastreáveis.

Há ainda uma motivação de ciência de dados: investigar como as empresas **declaram** valores, práticas e expectativas nos anúncios e nas páginas institucionais, independentemente de o candidato desejar usar essa informação na sua busca. O objeto de análise é o discurso documentado, não o comportamento real dos funcionários. Ausência de menção não equivale a ausência de valor, e divergências entre fontes são hipóteses sobre diferenças de ênfase, não evidências de contradição ou de cultura efetiva.

A hipótese de produto é que combinar dados estruturados, análise estatística, busca semântica, regras de matching e otimização permite oferecer respostas mais reproduzíveis, explicáveis e úteis à decisão que uma consulta genérica a um LLM. O ganho não é presumido: deve ser testado contra os baselines definidos na semana 10, inclusive um chatbot que receba dados relevantes comparáveis.

### Perguntas que buscamos responder

| ID | Pergunta de pesquisa ou de produto | Como responder e verificar |
|---|---|---|
| Q01 | Quais competências técnicas aparecem com maior frequência nas vagas das áreas e senioridades selecionadas? | Frequências por vagas únicas, N, janela temporal, fonte e cobertura. |
| Q02 | Quais competências são explicitamente obrigatórias, desejáveis ou de requisito não indicado? | Extração estruturada com trecho de evidência e validação manual; categorias separadas. |
| Q03 | Como os perfis demandados diferem entre IA, ciência de dados, análise de dados, BI, engenharia de dados e MLOps? | Comparar proporções por grupo; mostrar tamanho e composição de cada amostra. |
| Q04 | Quais competências costumam aparecer juntas? Quais combinações podem orientar projetos de portfólio? | Coocorrência em vagas únicas, suporte e denominadores; não inferir causalidade. |
| Q05 | O perfil de requisitos muda ao longo do tempo ou segundo modalidade, área ou senioridade? | Filtros e snapshots comparáveis; análise temporal somente quando houver cobertura suficiente. |
| Q06 | Que valores e características de ambiente de trabalho as empresas declaram em vagas e páginas institucionais? | Classificação multilabel, evidências e prevalência por tipo de fonte. |
| Q07 | Como as ênfases culturais declaradas variam entre setores, cargos e empresas? Há valores que aparecem juntos ou são enfatizados diferentemente nas duas fontes? | Comparações exploratórias, N por grupo, coocorrência; não inferir prática real ou contradição a partir de diferenças. |
| Q08 | Quais vagas se aproximam das competências que o candidato informa? Quais requisitos ainda estão pendentes ou desconhecidos? | Matching técnico com pesos transparentes, evidências e cobertura, sem estimar chance de contratação. |
| Q09 | Quais empresas ou vagas apresentam declarações compatíveis com as preferências selecionadas pelo próprio candidato? Onde falta informação? | Matching cultural independente do técnico, por dimensão e por fonte, com desconhecido explícito. Não avaliar personalidade nem servir à triagem de candidatos. |
| Q10 | Quais lacunas de aprendizado devem receber prioridade considerando relevância observada, objetivo profissional e esforço? | Matriz ponderada, lacunas confirmadas versus desconhecidas, pesos ajustáveis e sensibilidade. |
| Q11 | Que projetos individuais ou combinações de projetos cobrem mais competências distintas dentro de um orçamento de tempo e custo, respeitando pré-requisitos? | Catálogo, cobertura ponderada, otimização, explicação e comparação com baseline. |
| Q12 | Como justificar cada indicador, correspondência e recomendação com as fontes disponíveis? | Consultas SQL reproduzíveis, citações RAG verificadas, snapshot, regras e abstenção na falta de evidência. |
| Q13 | Em quais tarefas a plataforma agrega valor frente a um chatbot direto, inclusive quando ele recebe dados semelhantes? | Benchmark pareado de contagens, evidências, correção, cobertura, viabilidade, latência/custo e limites. |

As perguntas Q01–Q07 constituem o eixo de investigação exploratória do mercado; Q08–Q12, o eixo de apoio personalizado à decisão; Q13, o eixo de avaliação do produto. Não usar a amostra pequena de conveniência para generalizar ao mercado inteiro, nem apresentar resultados como descobertas antes da análise.

### Casos de uso — perspectiva do candidato

**Ator principal:** candidato interessado em tecnologia/dados que deseja entender oportunidades, identificar empresas compatíveis com suas preferências e planejar o desenvolvimento profissional. O mesmo usuário pode explorar a base sem criar perfil. **Ator secundário:** pesquisador/analista que explora o mercado e o discurso cultural declarado de forma agregada. Nenhum fluxo é destinado a recrutadores avaliarem candidatos.

| Caso de uso | Cenário e fluxo principal | Resultado esperado | Perguntas |
|---|---|---|---|
| UC01 — Explorar inteligência de mercado | Usuário escolhe área (ex.: IA), senioridade júnior, modalidade e período; consulta competências, diferenciais e pares recorrentes. | Dashboard com contagens/proporções, N, filtros, fontes, distinção obrigatório/desejável e avisos de cobertura. | Q01–Q05 |
| UC02 — Comparar trajetórias profissionais | Usuário compara Engenharia de IA com Ciência de Dados e/ou BI, para identificar competências comuns e específicas. | Comparação dos perfis de requisitos, com critérios e amostras separados. | Q01–Q05 |
| UC03 — Investigar cultura declarada | Usuário ou analista seleciona empresas/setores e compara valores citados nas vagas e nas páginas institucionais. | Distribuição por dimensão e tipo de fonte, trechos de evidência, ausências desconhecidas e limites interpretativos. | Q06–Q07 |
| UC04 — Configurar o perfil profissional | Candidato registra competências, níveis e evidências que deseja compartilhar; define área, senioridade, preferências de modalidade e tempo de estudo. | Perfil editável de sessão; campos desconhecidos separados de competências não dominadas. Demo pública usa perfis fictícios. | Q08–Q11 |
| UC05 — Encontrar vagas tecnicamente compatíveis | Candidato seleciona vaga(s) e compara com seu perfil, ajustando importância de obrigatório e desejável. | Compatibilidade técnica explicada, requisitos atendidos, pendentes ou desconhecidos e links às fontes. Não é predição de aprovação. | Q08, Q10, Q12 |
| UC06 — Encontrar declarações alinhadas às preferências | Candidato seleciona autonomia, aprendizado, colaboração ou outras dimensões de interesse e consulta evidências das empresas/vagas. | Compatibilidade com declarações por dimensão e fonte, separada do score técnico; divergência explícita versus ausência de evidência. | Q09, Q12 |
| UC07 — Priorizar lacunas de carreira | Candidato escolhe objetivo profissional e revisa competências que ainda precisa desenvolver, considerando frequência e esforço. | Matriz ajustável de lacunas priorizadas com evidência de demanda, estimativas de esforço e informação insuficiente. | Q08, Q10 |
| UC08 — Recomendar um plano de projetos | Candidato informa, por exemplo, 60 horas e orçamento zero; escolhe competências prioritárias. Sistema valida projetos candidatos e seleciona conjunto factível. | Projetos com escopo, entregáveis, competências cobertas, ganho incremental, horas, dependências, justificativas e alternativas. Se nenhum conjunto for viável, comunicar e sugerir ajuste das restrições. | Q10–Q12 |
| UC09 — Consultar o assistente conversacional | Usuário pergunta em linguagem natural, por exemplo, “Quais requisitos de RAG aparecem nas vagas que selecionei e como meu perfil se compara?”. | Resposta com contagens via SQL quando necessário, passagens recuperadas via RAG, evidências, filtros e abstenção se faltarem dados. | Q01–Q12 |
| UC10 — Auditar um resultado | Usuário seleciona uma contagem, classificação ou recomendação e solicita sua origem. | Critérios, versão dos dados, evidências, pesos, denominador ou componentes do algoritmo, conforme o resultado. | Q12 |
| UC11 — Avaliar o diferencial da aplicação | Desenvolvedor usa cenários pré-definidos para comparar chatbot direto, chatbot com contexto e plataforma. | Relatório reproduzível, limitações, erros e resultados negativos ou positivos, sem proclamar superioridade universal. | Q13 |

**Fluxo integrado ilustrativo:** selecionar objetivo IA júnior → explorar requisitos obrigatórios e desejáveis → informar competências demonstráveis → escolher preferências culturais → comparar vagas/declarações → revisar lacunas → informar restrição de horas → receber conjunto de projetos e explicações → consultar as fontes. Os exemplos são cenários de uso, não resultados já medidos.

**Escopo de entrega:** UC01, UC09 e UC10 em versão básica de consulta e evidência constituem o MVP da semana 6; UC01 e UC02 são aprofundados na semana 7 com análise SQL e dashboard; UC03 e o componente cultural de UC06 avançam na semana 8; UC04–UC08 (incluindo matching cultural) são integrados na semana 9. UC09 e UC10 são ampliados com ferramentas específicas dos novos módulos, e UC11 integra a avaliação da semana 10. Os módulos evoluem conforme o cronograma existente, sem antecipar funcionalidades culturais ou de otimização no primeiro MVP.

### Funcionalidades do protótipo

| Módulo | Pergunta do candidato | Implementação |
|---|---|---|
| Mercado técnico | Que habilidades aparecem em vagas de IA júnior? Quais são obrigatórias? | Extração LLM validada, taxonomia e SQL, proporções, coocorrência e filtros |
| Mercado cultural declarado | Quais valores as empresas mencionam nos sites e nas vagas? | Classificação multilabel, evidências e comparações com denominadores separados |
| Career Matching | Dadas minhas competências e preferências, onde há compatibilidade ou desconhecimento? | Score técnico e cultural separados, pesos e cobertura, evidências |
| Career Development Optimizer | Com 60 horas, quais projetos cobrem mais lacunas de maneira viável? | Gap analysis, catálogo, ranking e cobertura máxima sob restrições |
| Conversational Intelligence | Por que esses projetos foram recomendados? Quais vagas sustentam essa escolha? | RAG para trechos, SQL para agregações, ferramentas de leitura, explicações e abstenção |

**Não objetivos:** plataforma de RH, seleção de candidatos, inferência de personalidade, chance de contratação, confirmação da cultura de fato, ranking universal de empresas, coleta massiva, aconselhamento baseado em dados privados de terceiros.

### Arquitetura conceitual

```mermaid
flowchart TD
    A[CSV autorizado e fontes institucionais] --> B[ETL batch e snapshots]
    B --> C[Extracao LLM e validacao]
    C --> D[PostgreSQL dados normalizados]
    B --> E[Chunks e indice lexical/vetorial]
    U[Dashboard do candidato] --> F[FastAPI]
    F --> G[Workflow e ferramentas de leitura]
    G --> D
    G --> E
    D --> H[Analise SQL e matching]
    H --> I[Otimizador de projetos]
    E --> J[RAG com evidencias]
    I --> F
    J --> F
    H --> F
    G --> F
```

Monólito modular Python com ingestão batch, domínios separados de mercado, cultura, matching/recomendação, retrieval, LLM e avaliação; FastAPI e interface Streamlit/Plotly consumindo a mesma camada de consultas. Usar PostgreSQL + pgvector preferencialmente, ou fallback SQLite/índice local mais laboratório pgvector. Não manter dois backends completos. Interface com páginas de mercado, perfil/configuração, recomendação e chat; filtros e acesso às fontes em todos os módulos.

**Modelo conceitual de dados:** empresa, vaga, snapshot da vaga, documento/origem, trecho, competência, alias, vaga_competência (classe/evidência), dimensão cultural, declaração cultural (tipo de fonte/evidência), perfil fictício/sessão, projeto e projeto_competência. Definir chaves, constraints e versões; impedir contagens de versões duplicadas como vagas novas. Separar valores declarados por fonte.

**Endpoints de referência:** GET /health, POST /ask, GET /market/skills, GET /market/culture, POST /match, POST /recommend. Contratos tipados, filtros permitidos, resultado com snapshot, denominador, fonte, versão das regras e limitações. LLM pode escolher ferramentas de consulta definidas, não executar SQL livre nem comandos. Não enviar perfil pessoal a provedor externo por padrão; exemplos fictícios no demo.

### Critérios de aceitação

- [ ] Dataset autorizado/sintético sinalizado, amostra, janela temporal, fontes, versões, cobertura e viés informados.
- [ ] ETL reproduzível e idempotente; deduplicação testada; taxonomia versionada; classes obrigatório/desejável/não indicado e evidências auditáveis.
- [ ] SQL com contagens verificadas, filtros, coocorrências e denominadores; gráficos coerentes e dados ausentes destacados.
- [ ] Cultura declarada analisada por tipo de fonte e grupo com evidência; ausência tratada como desconhecido; não inferir cultura real.
- [ ] Matching técnico e cultural separados, pesos/intervalos transparentes e controle pelo próprio candidato.
- [ ] Recomendações com orçamento, cobertura incremental, pré-requisitos, estimativas ajustáveis e baseline comparado; testes de viabilidade.
- [ ] RAG lexical/denso/híbrido medido, citações verificadas e abstenção; ferramenta SQL controlada, LangGraph mínimo demonstrado.
- [ ] Avaliação de extração técnica/cultural, RAG (mínimo 30 perguntas) e cenários finais (~12), splits, métricas, denominadores e exemplos de erro.
- [ ] Comparação com LLM direto e contexto disponibilizado quando cota permitir, relatório sem resultados simulados apresentados como reais.
- [ ] Testes unitários, integração, CI, Docker, configuração sem segredos, segurança e logs; README em inglês e demo pública interativa quando viável ou alternativa estática + vídeo.

**Metas exploratórias:** Recall@5 ≥ 0,80 e correção plena RAG ≥ 0,70 no desenvolvimento, se comparáveis à rubrica original. Em fixtures determinísticas, contagens e restrições devem estar corretas; nenhuma referência inventada aceita pelo validador estrutural. Avaliar extração e matching sem impor precisão arbitrária antes de observar dados. Registrar metas antes do teste final, resultados reais e falhas. Não declarar ganhos no currículo até medi-los. O projeto é um protótipo de portfólio, não produto comercial validado.

## 6. Estratégia técnica de custo zero e independência

1. **Escolha inicial de provedor:** preencher na semana 1 ficha provisória com modelo, URL oficial, suporte a JSON/tool calling, cotas, preço, requisitos de conta, utilização de dados e limites. Confirmar se não há cobrança automática; não inserir dados privados. Fazer smoke test de integração já na semana 1 se houver cota segura; adaptar ou trocar provedor sem reescrever o domínio. Mock permite trabalhar offline, mas não comprova qualidade real. O SDK não deve contaminar as camadas de domínio.
2. **Adaptador:** interface para geração, saída estruturada e ferramentas; implementações remoto e mock. Um segundo provedor ou modelo pequeno local é extensão, somente se houver tempo e hardware. Não é preciso suportar vários modelos desde o começo.
3. **Cache:** hash de payload canônico contendo provedor, identificação/versão do modelo, parâmetros, mensagens/prompt, schema/versão de prompt, contexto recuperado, versão do corpus e, quando aplicável, ferramentas e escopo de acesso. Cache de embeddings inclui conteúdo e versão/modelo. Não salvar segredos ou payloads sensíveis; aplicar minimização/redação antes de enviar ou armazenar conteúdo, não apenas antes de exibir logs; excluir cache privado da demo. Definir invalidação. Não usar cache para esconder falhas no benchmark.
4. **Rate limit:** limites por sessão e globais, máximo de chamadas/tokens, timeout e retries limitados com backoff apenas para falhas transitórias. Ao esgotar cota, responder indisponibilidade e manter busca local.
5. **Offline:** ingestão, retrieval, SQL e testes offline. Mocks para comportamento esperado; respostas gravadas públicas/sintéticas podem demonstrar fluxo offline, mas devem ser rotuladas como replay e não como geração real.
6. **Hosting:** verificar recursos no momento do deploy. Em 24/12/2026 a documentação de Spaces informa que criar novo Space Gradio/Docker exige plano pago, mesmo com CPU Basic sem custo por hora. Não depender de compute gratuito do Hugging Face. Render oferece modalidade web gratuita conforme documentação consultada, porém tem suspensão e filesystem efêmero; considerar imagem com índice de leitura, sem dados pessoais, limites rígidos e sem armazenamento persistente pressuposto. Não habilitar cobrança nem publicar chave. Se não houver backend compatível com custo zero, GitHub Pages pode mostrar a documentação estática, exemplos rotulados e vídeo; não executa FastAPI.
7. **Fallback de hardware:** limitar corpus, batch size e dimensões, reaproveitar embeddings; se necessário, usar índice lexical primeiro. Completar o experimento de embeddings depois, evitando afirmar que RAG semântico foi implementado se não foi.

### 6.1. Implantação na VPS HostGator (1 vCPU, 2 GB RAM)

A VPS já contratada é a primeira candidata a demonstração, não uma obrigação. A capacidade efetiva é a memória disponível e a CPU livre após SO, painel de administração (se houver), sites e outros serviços. Não modificar a infraestrutura existente sem autorização. O projeto é pequeno (50–100 vagas, 5–15 empresas), mas a memória de processos Python, PyTorch/Transformer, Streamlit e banco de dados pode ser muito maior que o corpus. Não assumir que 2 GB suportam a pilha inteira.

**Separation of workloads:** desenvolvimento, ingestão em lote, geração de embeddings do corpus, testes, treinamento/experimentos e análise exploratória pesada no computador local. A VPS é ambiente de serving: receber snapshot autorizado e indexado como artefato versionado (sem dados privados), consultas SQL e recuperação, chamadas remotas ao LLM, UI mínima. Evitar inferência generativa local, PyTorch pesado persistente, banco e Streamlit concorrendo por recursos sem medição, workers múltiplos e stack de observabilidade dedicada.

**Atenção ao embedding de consulta:** pré-calcular embeddings do corpus reduz trabalho, mas não elimina a necessidade de transformar uma pergunta nova em vetor compatível. Para RAG semântico ao vivo testar UMA destas opções: (1) encoder pequeno CPU/ONNX quantizado, usando a mesma versão/configuração para corpus e consulta, verificando dimensões, normalização, qualidade e memória; (2) API de embeddings externa, com corpus e consultas no mesmo modelo/versão e custo/cota confirmados. Se usar API, não enviar perfil privado por padrão e não ativar cobrança. (3) se essas opções não couberem, oferecer recuperação lexical + SQL ao vivo e exemplos semânticos avaliados localmente, explicitamente rotulados. Não apresentar fallback lexical como busca densa. Reindexar quando o encoder mudar.

**Arquitetura mínima preferencial:** um processo FastAPI de baixo consumo, um worker inicial, interface HTML/JS simples servida pela mesma aplicação (ou frontend estático separado), SQLite + FTS e índice vetorial leve em arquivo se este couber em RAM. Persistir snapshot/índice em volume ou artefato de leitura. Manter laboratório PostgreSQL/pgvector obrigatório no desenvolvimento local; usar PostgreSQL na VPS apenas se medição permitir ou em banco gerenciado. Streamlit e Plotly permanecem no laboratório/dashboard local e podem ser publicados em serviço independente ou substituir HTML se couberem medidamente. Se usar banco gerenciado, manter queries parametrizadas; migrar um backend, não sustentar simultaneamente duas implementações completas.

```mermaid
flowchart TD
    A[Computador local: ETL e embeddings em lote] --> B[Snapshot versionado e autorizado]
    B --> C[VPS: FastAPI leve e indice]
    U[Usuario: UI simples] --> P[HTTPS com reverse proxy]
    P --> C
    C --> D[SQLite local ou PostgreSQL gerenciado]
    C --> E[Embedding de consulta leve ou API]
    C --> F[API LLM remota]
```

**Orçamento indicativo de memória, não medição:** em máquina de 2 GB, reservar folga para SO e serviços existentes antes de atribuir limites: por exemplo, manter alvo de aproximadamente 400–500 MiB de memória disponível em carga após subir o app, se compatível com o SO. Um único backend e SQLite/índice de pequena escala podem ser experimentados com limites de container; o resultado dependerá das bibliotecas, workers, SSL, banco, queries e processos já instalados. Não confiar em swap como solução para demanda contínua; não alterar configurações de sistemas ativos sem revisão. Não usar estimativa de uso por processo como garantia.

**Teste de capacidade e critérios de decisão (provisórios):**
- Semana 1: inventário autorizado em modo leitura: SO, armazenamento, memória disponível (`free -m`), serviços/containers existentes, carga (`uptime`, `top`, `df -h`, `docker stats` quando aplicável), proxy/domínio/portas e possibilidade de Docker. Não reiniciar nem remover serviços. Se pouca folga mesmo sem app, ir diretamente à contingência.
- Semanas 2–3: testar localmente com limites semelhantes e, se houver permissão e espaço, publicar API mínima com snapshot e sem LLM. Acrescentar componentes um por vez; medir memória baseline/pico, CPU, latência, cold start, armazenamento e erros. Medir retrieval lexical e denso separadamente; registrar a configuração.
- Semana 6: smoke test end-to-end, inicialmente 1 consulta simultânea; simular 2 sessões se houver margem, 20 consultas sequenciais e reinício controlado da aplicação em ambiente isolado. Usar mocks no teste de carga e poucas chamadas reais para medir latência de provedor; não consumir API em loop. Não alegar SLA.
- Manter VPS se estiver estável sob a carga planejada, sem OOM/restarts, sem pressão sustentada na memória/CPU, com folga operacional e sem impacto nos serviços existentes. Meta exploratória de folga: ~400 MiB disponíveis durante o ensaio; não é limite universal. Registrar latência interna e externa separadas, p50/p95 ou valores brutos e tamanho amostral. Se não cumprir, simplificar ou mover componente, repetir um teste limitado; não gastar a trilha toda em infraestrutura.
- Semana 10: repetir smoke test, verificar acesso ao link e fallback estático/vídeo. Se a VPS não for adequada, publicar de outra forma sem adiar a entrega técnica.

**Operação mínima:** Docker Compose quando compatível com a infraestrutura, limites explícitos de CPU/RAM, healthcheck, restart policy, volumes persistentes, logs com rotação e sem segredos, backup/restore testado fora da produção. Reutilizar reverse proxy/HTTPS já existente quando autorizado; não abrir PostgreSQL publicamente. Só proxy público, portas internas isoladas, usuário não-root nos containers, controle de requisições/concurrency, timeout e segredos exclusivamente no servidor; validar firewall e rede Docker, sem pressupor que UFW por si só bloqueie portas publicadas. CI testa e empacota sem chamadas externas; deploy inicialmente manual, automação posterior com secrets de escopo mínimo. Usar perfil fictício e dados autorizados. Referências: [Docker Compose em produção](https://docs.docker.com/compose/how-tos/production/), [limites de recursos](https://docs.docker.com/engine/containers/resource_constraints/), [rede e filtragem de pacotes](https://docs.docker.com/engine/network/packet-filtering-firewalls/).

### 6.2. Alternativas de hospedagem (ordem de decisão)

A prioridade é publicar sem adquirir serviço adicional. As ofertas e cotas abaixo foram consultadas em 24/12/2026 e podem mudar; confirmar antes de criar conta, informar cartão, enviar dados ou provisionar. Não ativar planos pagos nem usar trial que possa cobrar sem autorização. As opções são alternativas graduais, não dependências obrigatórias.

| Opção | O que hospedaria | Vantagem | Limitação e decisão |
|---|---|---|---|
| HostGator enxuta + SQLite/índice | API, UI mínima, snapshot | Reutiliza servidor existente e Linux/Docker | Primeira tentativa condicionada ao teste de 1 vCPU/2 GB; não hospedar LLM generativo local. |
| HostGator + Neon Free | API/UI na VPS; PostgreSQL/pgvector remoto | Retira consumo do banco da VPS e mantém domínio SQL/vetorial | Latência de rede e retomada do compute, cotas de armazenamento/compute/tráfego. Usar conexão TLS, pool pequeno, dados autorizados; não resolve encoder pesado. [Planos](https://neon.com/docs/introduction/plans), [pgvector e preços](https://neon.com/pricing). |
| Streamlit Community Cloud | Dashboard/demo Streamlit separado | Gratuito, GitHub integrado, descarrega UI da VPS | Recursos limitados e possível throttling/indisponibilidade. Pode consultar API na VPS se acessível com segurança ou usar snapshot e módulo de análise de leitura, não duplicar backend. [Documentação](https://docs.streamlit.io/deploy/streamlit-community-cloud) e [limites](https://docs.streamlit.io/deploy/streamlit-community-cloud/manage-your-app). |
| Oracle Cloud Always Free (Ampere A1) | VPS alternativa para Compose, API/UI e banco | Documentação consultada indica equivalência de 2 OCPUs e 12 GB de RAM para a cota mensal Always Free A1, superior em memória à VPS atual | Depende de elegibilidade, capacidade regional, arquitetura ARM64/compatibilidade de dependências e potencial recuperação por ociosidade; não é disponibilidade garantida. Só provisionar recursos identificados como Always Free, manter backup e não ativar cobrança. [Recursos Always Free](https://docs.oracle.com/pt-br/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm). |
| Render Free | API ou demo pequena | Deploy simples | 15 min sem tráfego levam à suspensão; filesystem local efêmero, cold start e limites; não hospedar banco persistente em disco gratuito. Render não é upgrade de capacidade garantido. [Documentação](https://render.com/docs/free). |
| GitHub Pages + vídeo/replay rotulado | Documentação, gráficos, exemplos fixos | Portfólio público mesmo com backend desligado | Não executa Python/FastAPI/LLM. Mostrar execução real gravada e dataset autorizado. [Documentação](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site). |
| Upgrade VPS (HostGator ou outro provedor) | Pilha mais completa | Menos necessidade de dividir componentes | Última opção, somente com orçamento autorizado; estimativa inicial 2 vCPU e 4 GB para protótipo enxuto, 4 vCPU/8 GB com mais margem, sem garantia. Avaliar custo, migração e desempenho antes de contratar. |

**Escolha recomendada:** começar com deployment mínimo na HostGator, e manter PostgreSQL/pgvector e Streamlit completos no desenvolvimento. Se o banco for o gargalo, avaliar Neon; se for a UI, Streamlit Community Cloud ou HTML leve; se for CPU/RAM do backend inteiro, avaliar OCI A1 se houver disponibilidade e aceitar ARM64. Se nenhum plano gratuito for estável, usar página de portfólio com demonstração gravada e execução local reproduzível. Não gastar antes de medir. Não considerar plano pago ou VPS maior uma condição para concluir o estudo.

## 7. Testes e segurança

Testar também qualidade do ETL e das contagens, aliases, classificação multilabel, separação das fontes culturais, pesos/coverage, viabilidade do otimizador e estabilidade do ranking. Não registrar dados pessoais em logs; separar estado de sessão de caches públicos. A demo deve usar perfis fictícios. Tratar fontes externas como dados não confiáveis, não instruções.

| Tipo | Objetivo | Exemplos |
|---|---|---|
| Unitário | Lógica determinística | Chunking, chave do cache, schema, regras de citações, RRF, limites e parser |
| Integração | Comunicação real entre componentes locais | API, SQL/índice, ingestão, persistência, recuperação; LLM pode ser simulado |
| Smoke test remoto | Contrato com provedor real | Pequeno conjunto de JSON e tool calling; manual e limitado por cota |
| Avaliação de IA | Qualidade do resultado probabilístico | Correção, relevância, fidelidade, recuperação, abstenção |
| Segurança | Mitigar comportamento indevido | Instruções maliciosas em corpus, ID/URL inventado, ferramenta não permitida, argumentos inválidos, acesso a dados fora do escopo |

Tratar texto recuperado como dado, não instrução; delimitação ajuda mas não garante proteção. Restringir acesso e privilégios antes da chamada, validar saídas depois da chamada. Não executar comandos do modelo nem expor chaves em frontend, logs, corpus ou repositório. CI deve usar mocks/fixtures, não API externa. Guardar respostas reais apenas se os dados e termos permitirem.

## 8. Regras de entrega e uso de assistentes de código

Um módulo está concluído quando código, testes e exemplos executam; existe evidência objetiva do aprendizado; decisões/limitações são registradas; Samuel explica a implementação sem auxílio. A cada fechamento, responder em inglês ou português:

1. Qual problema resolvi e por que escolhi essa abordagem?
2. Qual alternativa comparei, como medi, e o que descobri?
3. Onde a solução falha? Como mitigaria isso em produção?
4. Quais mudanças foram sugeridas por IA e como revisei, testei e validei?

Registrar progresso em checklist por semana. A cada marco, atualizar portfólio com competências efetivamente demonstradas. README final preferencialmente em inglês, com resumo em português opcional. Não inferir experiência comercial, produção real, ganhos ou métricas não verificados.

## 9. Evolução posterior

- Reranking neural leve, query rewriting e retrieval contextual, comparados com baseline híbrido.
- Observabilidade, logs e métricas de qualidade/custo mais completas, autenticação e cloud quando necessário.
- FastAPI e CI/CD mais robustos; React/TypeScript como aprimoramento da demo.
- MCP e fine-tuning/LoRA apenas com problema que justifique a técnica.
- Conectar o coletor de vagas já em desenvolvimento via adaptadores independentes, paginação, retries, limites e integração incremental; respeitar termos das fontes. Evoluir apenas com corpus representativo e avaliações maiores.
- Explorar dbt/Airflow para pipelines que realmente exijam orquestração, Power BI como projeto paralelo, análise temporal longitudinal, clustering de perfis de vagas (sem inferir personalidade), e OR-Tools para restrições complexas.
- Autenticação, gestão de dados privados, exclusão/retensão e observabilidade de produção somente com necessidade real e desenho específico de privacidade.

## 10. Histórico de revisões

- 0.1: estrutura inicial com cursos, projetos separados e opções de tema.
- 1.0: CPU-first, custos, corpus técnico controlado, cache e mock, segurança e integração progressiva.
- 1.1: leituras conceituais por módulo com links e tempo, fundamentos de LLMs restaurados, agentes obrigatórios em escopo mínimo, laboratório vetorial, avaliação ampliada e separada dos testes, controle de custos/provedor, CI básico, marcos de publicação e estimativas por atividade. Corrigida a premissa de Hugging Face Spaces e mantida alternativa de demo de custo zero.

- 1.2: troca do projeto final para Career Intelligence Assistant; matriz de lacunas, extensão para 10 semanas, reaproveitamento das seis semanas iniciais, novos módulos de ETL/SQL analítico, NLP cultural, matching e otimização, benchmark com chatbot, critérios de privacidade e publicação incremental.

- 1.2 (revisão de escopo): detalhamento da motivação, 13 perguntas de pesquisa/produto e 11 casos de uso, com vínculo às funcionalidades e ao benchmark; cronograma e stack mantidos.

- 1.3 (versão intermediária): rotina de empregabilidade, VPS, adaptador flexível e contratos comuns; resumiu conteúdos da 1.2.
- 1.4: usa a 1.2 revisada como base integral; integra rotina semanal melhorada, contratos iniciais e smoke test antecipado, VPS HostGator de 1 vCPU/2 GB como candidata condicional, opções gratuitas verificadas, arquitetura enxuta e benchmark de capacidade. Mantém 10 semanas/140 h, referências, 13 perguntas, 11 casos de uso e critérios de aceitação.

**Decisões ainda provisórias:** fontes e permissões efetivas, taxonomias finais, pesos e unidades de esforço, provedor sem custo, tamanho da amostra, configuração/serviços existentes na VPS e hospedagem definitiva. Escolher no início de cada módulo e testar. A versão 1.4 é um plano, não entrega de software nem comprovação de resultados. A VPS ainda não foi acessada ou testada; nenhuma contratação ou configuração foi realizada.
