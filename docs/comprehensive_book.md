# Comprehensive Repository Documentation Book

This document stitches together the complete documentation of the repository.

---

# Table of Contents

1. [Root Directory](#root)
2. [.github](#.github)
3. [.github/ISSUE_TEMPLATE](#.github-issue_template)
4. [.github/workflows](#.github-workflows)
5. [.semversioner](#.semversioner)
6. [.vscode](#.vscode)
7. [examples_notebooks](#examples_notebooks)
8. [examples_notebooks/community_contrib](#examples_notebooks-community_contrib)
9. [examples_notebooks/community_contrib/neo4j](#examples_notebooks-community_contrib-neo4j)
10. [examples_notebooks/community_contrib/yfiles-jupyter-graphs](#examples_notebooks-community_contrib-yfiles-jupyter-graphs)
11. [examples_notebooks/inputs](#examples_notebooks-inputs)
12. [examples_notebooks/inputs/operation dulce](#examples_notebooks-inputs-operation-dulce)
13. [examples_notebooks/inputs/operation dulce/lancedb](#examples_notebooks-inputs-operation-dulce-lancedb)
14. [examples_notebooks/inputs/operation dulce/lancedb/entity_description_embeddings.lance](#examples_notebooks-inputs-operation-dulce-lancedb-entity_description_embeddings.lance)
15. [examples_notebooks/inputs/operation dulce/lancedb/entity_description_embeddings.lance/_transactions](#examples_notebooks-inputs-operation-dulce-lancedb-entity_description_embeddings.lance-_transactions)
16. [examples_notebooks/inputs/operation dulce/lancedb/entity_description_embeddings.lance/_versions](#examples_notebooks-inputs-operation-dulce-lancedb-entity_description_embeddings.lance-_versions)
17. [examples_notebooks/inputs/operation dulce/lancedb/entity_description_embeddings.lance/data](#examples_notebooks-inputs-operation-dulce-lancedb-entity_description_embeddings.lance-data)
18. [graphrag](#graphrag)
19. [graphrag/api](#graphrag-api)
20. [graphrag/cache](#graphrag-cache)
21. [graphrag/callbacks](#graphrag-callbacks)
22. [graphrag/cli](#graphrag-cli)
23. [graphrag/config](#graphrag-config)
24. [graphrag/config/models](#graphrag-config-models)
25. [graphrag/data_model](#graphrag-data_model)
26. [graphrag/factory](#graphrag-factory)
27. [graphrag/index](#graphrag-index)
28. [graphrag/index/input](#graphrag-index-input)
29. [graphrag/index/operations](#graphrag-index-operations)
30. [graphrag/index/operations/build_noun_graph](#graphrag-index-operations-build_noun_graph)
31. [graphrag/index/operations/build_noun_graph/np_extractors](#graphrag-index-operations-build_noun_graph-np_extractors)
32. [graphrag/index/operations/chunk_text](#graphrag-index-operations-chunk_text)
33. [graphrag/index/operations/embed_graph](#graphrag-index-operations-embed_graph)
34. [graphrag/index/operations/embed_text](#graphrag-index-operations-embed_text)
35. [graphrag/index/operations/embed_text/strategies](#graphrag-index-operations-embed_text-strategies)
36. [graphrag/index/operations/extract_covariates](#graphrag-index-operations-extract_covariates)
37. [graphrag/index/operations/extract_graph](#graphrag-index-operations-extract_graph)
38. [graphrag/index/operations/layout_graph](#graphrag-index-operations-layout_graph)
39. [graphrag/index/operations/summarize_communities](#graphrag-index-operations-summarize_communities)
40. [graphrag/index/operations/summarize_communities/graph_context](#graphrag-index-operations-summarize_communities-graph_context)
41. [graphrag/index/operations/summarize_communities/text_unit_context](#graphrag-index-operations-summarize_communities-text_unit_context)
42. [graphrag/index/operations/summarize_descriptions](#graphrag-index-operations-summarize_descriptions)
43. [graphrag/index/run](#graphrag-index-run)
44. [graphrag/index/text_splitting](#graphrag-index-text_splitting)
45. [graphrag/index/typing](#graphrag-index-typing)
46. [graphrag/index/update](#graphrag-index-update)
47. [graphrag/index/utils](#graphrag-index-utils)
48. [graphrag/index/workflows](#graphrag-index-workflows)
49. [graphrag/language_model](#graphrag-language_model)
50. [graphrag/language_model/cache](#graphrag-language_model-cache)
51. [graphrag/language_model/events](#graphrag-language_model-events)
52. [graphrag/language_model/protocol](#graphrag-language_model-protocol)
53. [graphrag/language_model/providers](#graphrag-language_model-providers)
54. [graphrag/language_model/providers/fnllm](#graphrag-language_model-providers-fnllm)
55. [graphrag/language_model/providers/litellm](#graphrag-language_model-providers-litellm)
56. [graphrag/language_model/providers/litellm/request_wrappers](#graphrag-language_model-providers-litellm-request_wrappers)
57. [graphrag/language_model/providers/litellm/services](#graphrag-language_model-providers-litellm-services)
58. [graphrag/language_model/providers/litellm/services/rate_limiter](#graphrag-language_model-providers-litellm-services-rate_limiter)
59. [graphrag/language_model/providers/litellm/services/retry](#graphrag-language_model-providers-litellm-services-retry)
60. [graphrag/language_model/response](#graphrag-language_model-response)
61. [graphrag/logger](#graphrag-logger)
62. [graphrag/prompt_tune](#graphrag-prompt_tune)
63. [graphrag/prompt_tune/generator](#graphrag-prompt_tune-generator)
64. [graphrag/prompt_tune/loader](#graphrag-prompt_tune-loader)
65. [graphrag/prompt_tune/prompt](#graphrag-prompt_tune-prompt)
66. [graphrag/prompt_tune/template](#graphrag-prompt_tune-template)
67. [graphrag/prompts](#graphrag-prompts)
68. [graphrag/prompts/index](#graphrag-prompts-index)
69. [graphrag/prompts/query](#graphrag-prompts-query)
70. [graphrag/query](#graphrag-query)
71. [graphrag/query/context_builder](#graphrag-query-context_builder)
72. [graphrag/query/input](#graphrag-query-input)
73. [graphrag/query/input/loaders](#graphrag-query-input-loaders)
74. [graphrag/query/input/retrieval](#graphrag-query-input-retrieval)
75. [graphrag/query/llm](#graphrag-query-llm)
76. [graphrag/query/question_gen](#graphrag-query-question_gen)
77. [graphrag/query/structured_search](#graphrag-query-structured_search)
78. [graphrag/query/structured_search/basic_search](#graphrag-query-structured_search-basic_search)
79. [graphrag/query/structured_search/drift_search](#graphrag-query-structured_search-drift_search)
80. [graphrag/query/structured_search/global_search](#graphrag-query-structured_search-global_search)
81. [graphrag/query/structured_search/local_search](#graphrag-query-structured_search-local_search)
82. [graphrag/storage](#graphrag-storage)
83. [graphrag/tokenizer](#graphrag-tokenizer)
84. [graphrag/utils](#graphrag-utils)
85. [graphrag/vector_stores](#graphrag-vector_stores)
86. [scripts](#scripts)
87. [tests](#tests)
88. [tests/fixtures](#tests-fixtures)
89. [tests/fixtures/azure](#tests-fixtures-azure)
90. [tests/fixtures/azure/input](#tests-fixtures-azure-input)
91. [tests/fixtures/min-csv](#tests-fixtures-min-csv)
92. [tests/fixtures/min-csv/input](#tests-fixtures-min-csv-input)
93. [tests/fixtures/text](#tests-fixtures-text)
94. [tests/fixtures/text/input](#tests-fixtures-text-input)
95. [tests/fixtures/text/prompts](#tests-fixtures-text-prompts)
96. [tests/integration](#tests-integration)
97. [tests/integration/cache](#tests-integration-cache)
98. [tests/integration/language_model](#tests-integration-language_model)
99. [tests/integration/logging](#tests-integration-logging)
100. [tests/integration/storage](#tests-integration-storage)
101. [tests/integration/vector_stores](#tests-integration-vector_stores)
102. [tests/notebook](#tests-notebook)
103. [tests/smoke](#tests-smoke)
104. [tests/unit](#tests-unit)
105. [tests/unit/config](#tests-unit-config)
106. [tests/unit/config/fixtures](#tests-unit-config-fixtures)
107. [tests/unit/config/fixtures/minimal_config](#tests-unit-config-fixtures-minimal_config)
108. [tests/unit/config/fixtures/minimal_config_missing_env_var](#tests-unit-config-fixtures-minimal_config_missing_env_var)
109. [tests/unit/config/fixtures/timestamp_dirs](#tests-unit-config-fixtures-timestamp_dirs)
110. [tests/unit/config/fixtures/timestamp_dirs/20240812-120000](#tests-unit-config-fixtures-timestamp_dirs-20240812-120000)
111. [tests/unit/indexing](#tests-unit-indexing)
112. [tests/unit/indexing/cache](#tests-unit-indexing-cache)
113. [tests/unit/indexing/graph](#tests-unit-indexing-graph)
114. [tests/unit/indexing/graph/extractors](#tests-unit-indexing-graph-extractors)
115. [tests/unit/indexing/graph/extractors/community_reports](#tests-unit-indexing-graph-extractors-community_reports)
116. [tests/unit/indexing/graph/utils](#tests-unit-indexing-graph-utils)
117. [tests/unit/indexing/input](#tests-unit-indexing-input)
118. [tests/unit/indexing/input/data](#tests-unit-indexing-input-data)
119. [tests/unit/indexing/input/data/multiple-csvs](#tests-unit-indexing-input-data-multiple-csvs)
120. [tests/unit/indexing/input/data/multiple-jsons](#tests-unit-indexing-input-data-multiple-jsons)
121. [tests/unit/indexing/input/data/multiple-txts](#tests-unit-indexing-input-data-multiple-txts)
122. [tests/unit/indexing/input/data/one-csv](#tests-unit-indexing-input-data-one-csv)
123. [tests/unit/indexing/input/data/one-json-multiple-objects](#tests-unit-indexing-input-data-one-json-multiple-objects)
124. [tests/unit/indexing/input/data/one-json-one-object](#tests-unit-indexing-input-data-one-json-one-object)
125. [tests/unit/indexing/input/data/one-txt](#tests-unit-indexing-input-data-one-txt)
126. [tests/unit/indexing/operations](#tests-unit-indexing-operations)
127. [tests/unit/indexing/operations/chunk_text](#tests-unit-indexing-operations-chunk_text)
128. [tests/unit/indexing/text_splitting](#tests-unit-indexing-text_splitting)
129. [tests/unit/indexing/verbs](#tests-unit-indexing-verbs)
130. [tests/unit/indexing/verbs/entities](#tests-unit-indexing-verbs-entities)
131. [tests/unit/indexing/verbs/entities/extraction](#tests-unit-indexing-verbs-entities-extraction)
132. [tests/unit/indexing/verbs/entities/extraction/strategies](#tests-unit-indexing-verbs-entities-extraction-strategies)
133. [tests/unit/indexing/verbs/entities/extraction/strategies/graph_intelligence](#tests-unit-indexing-verbs-entities-extraction-strategies-graph_intelligence)
134. [tests/unit/indexing/verbs/helpers](#tests-unit-indexing-verbs-helpers)
135. [tests/unit/litellm_services](#tests-unit-litellm_services)
136. [tests/unit/query](#tests-unit-query)
137. [tests/unit/query/context_builder](#tests-unit-query-context_builder)
138. [tests/unit/query/data](#tests-unit-query-data)
139. [tests/unit/query/data/defaults](#tests-unit-query-data-defaults)
140. [tests/unit/query/data/defaults/output](#tests-unit-query-data-defaults-output)
141. [tests/unit/query/data/defaults/output/20240812-120000](#tests-unit-query-data-defaults-output-20240812-120000)
142. [tests/unit/query/data/defaults/output/20240812-121000](#tests-unit-query-data-defaults-output-20240812-121000)
143. [tests/unit/query/data/empty](#tests-unit-query-data-empty)
144. [tests/unit/query/data/empty/something-else](#tests-unit-query-data-empty-something-else)
145. [tests/unit/query/data/hidden](#tests-unit-query-data-hidden)
146. [tests/unit/query/data/hidden/output](#tests-unit-query-data-hidden-output)
147. [tests/unit/query/data/hidden/output/.another](#tests-unit-query-data-hidden-output-.another)
148. [tests/unit/query/data/hidden/output/20240812-120000](#tests-unit-query-data-hidden-output-20240812-120000)
149. [tests/unit/query/data/hidden/output/20240812-121000](#tests-unit-query-data-hidden-output-20240812-121000)
150. [tests/unit/query/data/non-numeric](#tests-unit-query-data-non-numeric)
151. [tests/unit/query/data/non-numeric/output](#tests-unit-query-data-non-numeric-output)
152. [tests/unit/query/data/non-numeric/output/20240812-120000](#tests-unit-query-data-non-numeric-output-20240812-120000)
153. [tests/unit/query/data/non-numeric/output/20240812-121000](#tests-unit-query-data-non-numeric-output-20240812-121000)
154. [tests/unit/query/data/non-numeric/output/something-else](#tests-unit-query-data-non-numeric-output-something-else)
155. [tests/unit/query/input](#tests-unit-query-input)
156. [tests/unit/query/input/retrieval](#tests-unit-query-input-retrieval)
157. [tests/unit/utils](#tests-unit-utils)
158. [tests/verbs](#tests-verbs)
159. [tests/verbs/data](#tests-verbs-data)
160. [unified-search-app](#unified-search-app)
161. [unified-search-app/app](#unified-search-app-app)
162. [unified-search-app/app/knowledge_loader](#unified-search-app-app-knowledge_loader)
163. [unified-search-app/app/knowledge_loader/data_sources](#unified-search-app-app-knowledge_loader-data_sources)
164. [unified-search-app/app/rag](#unified-search-app-app-rag)
165. [unified-search-app/app/state](#unified-search-app-app-state)
166. [unified-search-app/app/ui](#unified-search-app-app-ui)
167. [unified-search-app/images](#unified-search-app-images)

---


# Root Directory

# Documentation: Root Directory

## Overview

**Path**: `root`
**Purpose**: Repository root containing main configuration and entry points

## Contents

This folder contains 21 file(s).

### File Type Breakdown

- **.md**: 9 file(s)
- **no extension**: 4 file(s)
- **.yaml**: 2 file(s)
- **.py**: 2 file(s)
- **.txt**: 1 file(s)
- **.yml**: 1 file(s)
- **.lock**: 1 file(s)
- **.toml**: 1 file(s)


## Concepts

- Contains 2 Python module(s)
- **README.md**: Documentation and overview
- **.gitignore**: Git ignore patterns
- **pyproject.toml**: Python project configuration


## Flows

- Entry point for the repository
- Configuration files define overall project behavior


---
*Generated by Repository Book Generator*


---


# .github

# Documentation: .github

## Overview

**Path**: `.github`
**Purpose**: GitHub configuration (workflows, templates)

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.md**: 1 file(s)
- **.yml**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# .github/ISSUE_TEMPLATE

# Documentation: .github/ISSUE_TEMPLATE

## Overview

**Path**: `.github/ISSUE_TEMPLATE`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 4 file(s).

### File Type Breakdown

- **.yml**: 4 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# .github/workflows

# Documentation: .github/workflows

## Overview

**Path**: `.github/workflows`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 9 file(s).

### File Type Breakdown

- **.yml**: 9 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# .semversioner

# Documentation: .semversioner

## Overview

**Path**: `.semversioner`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 30 file(s).

### File Type Breakdown

- **.json**: 30 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# .vscode

# Documentation: .vscode

## Overview

**Path**: `.vscode`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.json**: 3 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# examples_notebooks

# Documentation: examples_notebooks

## Overview

**Path**: `examples_notebooks`
**Purpose**: Example code and demonstrations

## Contents

This folder contains 0 file(s).

### File Type Breakdown



## Concepts

No specific concepts identified for this folder.


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# examples_notebooks/community_contrib

# Documentation: examples_notebooks/community_contrib

## Overview

**Path**: `examples_notebooks/community_contrib`
**Purpose**: Example code and demonstrations

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.md**: 1 file(s)


## Concepts

- **README.md**: Documentation and overview


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# examples_notebooks/community_contrib/neo4j

# Documentation: examples_notebooks/community_contrib/neo4j

## Overview

**Path**: `examples_notebooks/community_contrib/neo4j`
**Purpose**: Example code and demonstrations

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.ipynb**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# examples_notebooks/community_contrib/yfiles-jupyter-graphs

# Documentation: examples_notebooks/community_contrib/yfiles-jupyter-graphs

## Overview

**Path**: `examples_notebooks/community_contrib/yfiles-jupyter-graphs`
**Purpose**: Example code and demonstrations

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.ipynb**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# examples_notebooks/inputs

# Documentation: examples_notebooks/inputs

## Overview

**Path**: `examples_notebooks/inputs`
**Purpose**: Example code and demonstrations

## Contents

This folder contains 0 file(s).

### File Type Breakdown



## Concepts

No specific concepts identified for this folder.


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# examples_notebooks/inputs/operation dulce

# Documentation: examples_notebooks/inputs/operation dulce

## Overview

**Path**: `examples_notebooks/inputs/operation dulce`
**Purpose**: Example code and demonstrations

## Contents

This folder contains 0 file(s).

### File Type Breakdown



## Concepts

No specific concepts identified for this folder.


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# examples_notebooks/inputs/operation dulce/lancedb

# Documentation: examples_notebooks/inputs/operation dulce/lancedb

## Overview

**Path**: `examples_notebooks/inputs/operation dulce/lancedb`
**Purpose**: Example code and demonstrations

## Contents

This folder contains 0 file(s).

### File Type Breakdown



## Concepts

No specific concepts identified for this folder.


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# examples_notebooks/inputs/operation dulce/lancedb/entity_description_embeddings.lance

# Documentation: examples_notebooks/inputs/operation dulce/lancedb/entity_description_embeddings.lance

## Overview

**Path**: `examples_notebooks/inputs/operation dulce/lancedb/entity_description_embeddings.lance`
**Purpose**: Example code and demonstrations

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.manifest**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# examples_notebooks/inputs/operation dulce/lancedb/entity_description_embeddings.lance/_transactions

# Documentation: examples_notebooks/inputs/operation dulce/lancedb/entity_description_embeddings.lance/_transactions

## Overview

**Path**: `examples_notebooks/inputs/operation dulce/lancedb/entity_description_embeddings.lance/_transactions`
**Purpose**: Example code and demonstrations

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.txn**: 2 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# examples_notebooks/inputs/operation dulce/lancedb/entity_description_embeddings.lance/_versions

# Documentation: examples_notebooks/inputs/operation dulce/lancedb/entity_description_embeddings.lance/_versions

## Overview

**Path**: `examples_notebooks/inputs/operation dulce/lancedb/entity_description_embeddings.lance/_versions`
**Purpose**: Example code and demonstrations

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.manifest**: 2 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# examples_notebooks/inputs/operation dulce/lancedb/entity_description_embeddings.lance/data

# Documentation: examples_notebooks/inputs/operation dulce/lancedb/entity_description_embeddings.lance/data

## Overview

**Path**: `examples_notebooks/inputs/operation dulce/lancedb/entity_description_embeddings.lance/data`
**Purpose**: Data files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.lance**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag

# Documentation: graphrag

## Overview

**Path**: `graphrag`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.py**: 2 file(s)
- **.typed**: 1 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/api

# Documentation: graphrag/api

## Overview

**Path**: `graphrag/api`
**Purpose**: API definitions and endpoints

## Contents

This folder contains 4 file(s).

### File Type Breakdown

- **.py**: 4 file(s)


## Concepts

- Contains 4 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/cache

# Documentation: graphrag/cache

## Overview

**Path**: `graphrag/cache`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 6 file(s).

### File Type Breakdown

- **.py**: 6 file(s)


## Concepts

- Contains 6 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/callbacks

# Documentation: graphrag/callbacks

## Overview

**Path**: `graphrag/callbacks`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 8 file(s).

### File Type Breakdown

- **.py**: 8 file(s)


## Concepts

- Contains 8 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/cli

# Documentation: graphrag/cli

## Overview

**Path**: `graphrag/cli`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 6 file(s).

### File Type Breakdown

- **.py**: 6 file(s)


## Concepts

- Contains 6 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/config

# Documentation: graphrag/config

## Overview

**Path**: `graphrag/config`
**Purpose**: Configuration files

## Contents

This folder contains 11 file(s).

### File Type Breakdown

- **.py**: 11 file(s)


## Concepts

- Contains 11 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Configuration files are loaded at application startup
- Settings defined here affect application behavior


---
*Generated by Repository Book Generator*


---


# graphrag/config/models

# Documentation: graphrag/config/models

## Overview

**Path**: `graphrag/config/models`
**Purpose**: Data models and schemas

## Contents

This folder contains 25 file(s).

### File Type Breakdown

- **.py**: 25 file(s)


## Concepts

- Contains 25 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Configuration files are loaded at application startup
- Settings defined here affect application behavior


---
*Generated by Repository Book Generator*


---


# graphrag/data_model

# Documentation: graphrag/data_model

## Overview

**Path**: `graphrag/data_model`
**Purpose**: Data models and schemas

## Contents

This folder contains 12 file(s).

### File Type Breakdown

- **.py**: 12 file(s)


## Concepts

- Contains 12 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/factory

# Documentation: graphrag/factory

## Overview

**Path**: `graphrag/factory`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index

# Documentation: graphrag/index

## Overview

**Path**: `graphrag/index`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/input

# Documentation: graphrag/index/input

## Overview

**Path**: `graphrag/index/input`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 6 file(s).

### File Type Breakdown

- **.py**: 6 file(s)


## Concepts

- Contains 6 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/operations

# Documentation: graphrag/index/operations

## Overview

**Path**: `graphrag/index/operations`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 11 file(s).

### File Type Breakdown

- **.py**: 11 file(s)


## Concepts

- Contains 11 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/operations/build_noun_graph

# Documentation: graphrag/index/operations/build_noun_graph

## Overview

**Path**: `graphrag/index/operations/build_noun_graph`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/operations/build_noun_graph/np_extractors

# Documentation: graphrag/index/operations/build_noun_graph/np_extractors

## Overview

**Path**: `graphrag/index/operations/build_noun_graph/np_extractors`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 9 file(s).

### File Type Breakdown

- **.py**: 9 file(s)


## Concepts

- Contains 9 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/operations/chunk_text

# Documentation: graphrag/index/operations/chunk_text

## Overview

**Path**: `graphrag/index/operations/chunk_text`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 5 file(s).

### File Type Breakdown

- **.py**: 5 file(s)


## Concepts

- Contains 5 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/operations/embed_graph

# Documentation: graphrag/index/operations/embed_graph

## Overview

**Path**: `graphrag/index/operations/embed_graph`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 4 file(s).

### File Type Breakdown

- **.py**: 4 file(s)


## Concepts

- Contains 4 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/operations/embed_text

# Documentation: graphrag/index/operations/embed_text

## Overview

**Path**: `graphrag/index/operations/embed_text`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/operations/embed_text/strategies

# Documentation: graphrag/index/operations/embed_text/strategies

## Overview

**Path**: `graphrag/index/operations/embed_text/strategies`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 4 file(s).

### File Type Breakdown

- **.py**: 4 file(s)


## Concepts

- Contains 4 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/operations/extract_covariates

# Documentation: graphrag/index/operations/extract_covariates

## Overview

**Path**: `graphrag/index/operations/extract_covariates`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 4 file(s).

### File Type Breakdown

- **.py**: 4 file(s)


## Concepts

- Contains 4 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/operations/extract_graph

# Documentation: graphrag/index/operations/extract_graph

## Overview

**Path**: `graphrag/index/operations/extract_graph`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 5 file(s).

### File Type Breakdown

- **.py**: 5 file(s)


## Concepts

- Contains 5 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/operations/layout_graph

# Documentation: graphrag/index/operations/layout_graph

## Overview

**Path**: `graphrag/index/operations/layout_graph`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 5 file(s).

### File Type Breakdown

- **.py**: 5 file(s)


## Concepts

- Contains 5 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/operations/summarize_communities

# Documentation: graphrag/index/operations/summarize_communities

## Overview

**Path**: `graphrag/index/operations/summarize_communities`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 8 file(s).

### File Type Breakdown

- **.py**: 8 file(s)


## Concepts

- Contains 8 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/operations/summarize_communities/graph_context

# Documentation: graphrag/index/operations/summarize_communities/graph_context

## Overview

**Path**: `graphrag/index/operations/summarize_communities/graph_context`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.py**: 3 file(s)


## Concepts

- Contains 3 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/operations/summarize_communities/text_unit_context

# Documentation: graphrag/index/operations/summarize_communities/text_unit_context

## Overview

**Path**: `graphrag/index/operations/summarize_communities/text_unit_context`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 4 file(s).

### File Type Breakdown

- **.py**: 4 file(s)


## Concepts

- Contains 4 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/operations/summarize_descriptions

# Documentation: graphrag/index/operations/summarize_descriptions

## Overview

**Path**: `graphrag/index/operations/summarize_descriptions`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 5 file(s).

### File Type Breakdown

- **.py**: 5 file(s)


## Concepts

- Contains 5 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/run

# Documentation: graphrag/index/run

## Overview

**Path**: `graphrag/index/run`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.py**: 3 file(s)


## Concepts

- Contains 3 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/text_splitting

# Documentation: graphrag/index/text_splitting

## Overview

**Path**: `graphrag/index/text_splitting`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.py**: 3 file(s)


## Concepts

- Contains 3 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/typing

# Documentation: graphrag/index/typing

## Overview

**Path**: `graphrag/index/typing`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 8 file(s).

### File Type Breakdown

- **.py**: 8 file(s)


## Concepts

- Contains 8 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/update

# Documentation: graphrag/index/update

## Overview

**Path**: `graphrag/index/update`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 5 file(s).

### File Type Breakdown

- **.py**: 5 file(s)


## Concepts

- Contains 5 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/utils

# Documentation: graphrag/index/utils

## Overview

**Path**: `graphrag/index/utils`
**Purpose**: Utility functions and helpers

## Contents

This folder contains 10 file(s).

### File Type Breakdown

- **.py**: 10 file(s)


## Concepts

- Contains 10 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/index/workflows

# Documentation: graphrag/index/workflows

## Overview

**Path**: `graphrag/index/workflows`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 24 file(s).

### File Type Breakdown

- **.py**: 24 file(s)


## Concepts

- Contains 24 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/language_model

# Documentation: graphrag/language_model

## Overview

**Path**: `graphrag/language_model`
**Purpose**: Data models and schemas

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.py**: 3 file(s)


## Concepts

- Contains 3 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/language_model/cache

# Documentation: graphrag/language_model/cache

## Overview

**Path**: `graphrag/language_model/cache`
**Purpose**: Data models and schemas

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/language_model/events

# Documentation: graphrag/language_model/events

## Overview

**Path**: `graphrag/language_model/events`
**Purpose**: Data models and schemas

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/language_model/protocol

# Documentation: graphrag/language_model/protocol

## Overview

**Path**: `graphrag/language_model/protocol`
**Purpose**: Data models and schemas

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/language_model/providers

# Documentation: graphrag/language_model/providers

## Overview

**Path**: `graphrag/language_model/providers`
**Purpose**: Data models and schemas

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.py**: 1 file(s)


## Concepts

- Contains 1 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/language_model/providers/fnllm

# Documentation: graphrag/language_model/providers/fnllm

## Overview

**Path**: `graphrag/language_model/providers/fnllm`
**Purpose**: Data models and schemas

## Contents

This folder contains 5 file(s).

### File Type Breakdown

- **.py**: 5 file(s)


## Concepts

- Contains 5 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/language_model/providers/litellm

# Documentation: graphrag/language_model/providers/litellm

## Overview

**Path**: `graphrag/language_model/providers/litellm`
**Purpose**: Data models and schemas

## Contents

This folder contains 5 file(s).

### File Type Breakdown

- **.py**: 5 file(s)


## Concepts

- Contains 5 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/language_model/providers/litellm/request_wrappers

# Documentation: graphrag/language_model/providers/litellm/request_wrappers

## Overview

**Path**: `graphrag/language_model/providers/litellm/request_wrappers`
**Purpose**: Data models and schemas

## Contents

This folder contains 5 file(s).

### File Type Breakdown

- **.py**: 5 file(s)


## Concepts

- Contains 5 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/language_model/providers/litellm/services

# Documentation: graphrag/language_model/providers/litellm/services

## Overview

**Path**: `graphrag/language_model/providers/litellm/services`
**Purpose**: Data models and schemas

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.py**: 1 file(s)


## Concepts

- Contains 1 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/language_model/providers/litellm/services/rate_limiter

# Documentation: graphrag/language_model/providers/litellm/services/rate_limiter

## Overview

**Path**: `graphrag/language_model/providers/litellm/services/rate_limiter`
**Purpose**: Data models and schemas

## Contents

This folder contains 4 file(s).

### File Type Breakdown

- **.py**: 4 file(s)


## Concepts

- Contains 4 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/language_model/providers/litellm/services/retry

# Documentation: graphrag/language_model/providers/litellm/services/retry

## Overview

**Path**: `graphrag/language_model/providers/litellm/services/retry`
**Purpose**: Data models and schemas

## Contents

This folder contains 7 file(s).

### File Type Breakdown

- **.py**: 7 file(s)


## Concepts

- Contains 7 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/language_model/response

# Documentation: graphrag/language_model/response

## Overview

**Path**: `graphrag/language_model/response`
**Purpose**: Data models and schemas

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.py**: 2 file(s)
- **.pyi**: 1 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/logger

# Documentation: graphrag/logger

## Overview

**Path**: `graphrag/logger`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 5 file(s).

### File Type Breakdown

- **.py**: 5 file(s)


## Concepts

- Contains 5 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/prompt_tune

# Documentation: graphrag/prompt_tune

## Overview

**Path**: `graphrag/prompt_tune`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.py**: 3 file(s)


## Concepts

- Contains 3 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/prompt_tune/generator

# Documentation: graphrag/prompt_tune/generator

## Overview

**Path**: `graphrag/prompt_tune/generator`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 11 file(s).

### File Type Breakdown

- **.py**: 11 file(s)


## Concepts

- Contains 11 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/prompt_tune/loader

# Documentation: graphrag/prompt_tune/loader

## Overview

**Path**: `graphrag/prompt_tune/loader`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/prompt_tune/prompt

# Documentation: graphrag/prompt_tune/prompt

## Overview

**Path**: `graphrag/prompt_tune/prompt`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 8 file(s).

### File Type Breakdown

- **.py**: 8 file(s)


## Concepts

- Contains 8 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/prompt_tune/template

# Documentation: graphrag/prompt_tune/template

## Overview

**Path**: `graphrag/prompt_tune/template`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 4 file(s).

### File Type Breakdown

- **.py**: 4 file(s)


## Concepts

- Contains 4 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/prompts

# Documentation: graphrag/prompts

## Overview

**Path**: `graphrag/prompts`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.py**: 1 file(s)


## Concepts

- Contains 1 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/prompts/index

# Documentation: graphrag/prompts/index

## Overview

**Path**: `graphrag/prompts/index`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 6 file(s).

### File Type Breakdown

- **.py**: 6 file(s)


## Concepts

- Contains 6 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/prompts/query

# Documentation: graphrag/prompts/query

## Overview

**Path**: `graphrag/prompts/query`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 8 file(s).

### File Type Breakdown

- **.py**: 8 file(s)


## Concepts

- Contains 8 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/query

# Documentation: graphrag/query

## Overview

**Path**: `graphrag/query`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.py**: 3 file(s)


## Concepts

- Contains 3 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/query/context_builder

# Documentation: graphrag/query/context_builder

## Overview

**Path**: `graphrag/query/context_builder`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 10 file(s).

### File Type Breakdown

- **.py**: 10 file(s)


## Concepts

- Contains 10 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/query/input

# Documentation: graphrag/query/input

## Overview

**Path**: `graphrag/query/input`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.py**: 1 file(s)


## Concepts

- Contains 1 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/query/input/loaders

# Documentation: graphrag/query/input/loaders

## Overview

**Path**: `graphrag/query/input/loaders`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.py**: 3 file(s)


## Concepts

- Contains 3 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/query/input/retrieval

# Documentation: graphrag/query/input/retrieval

## Overview

**Path**: `graphrag/query/input/retrieval`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 6 file(s).

### File Type Breakdown

- **.py**: 6 file(s)


## Concepts

- Contains 6 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/query/llm

# Documentation: graphrag/query/llm

## Overview

**Path**: `graphrag/query/llm`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/query/question_gen

# Documentation: graphrag/query/question_gen

## Overview

**Path**: `graphrag/query/question_gen`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.py**: 3 file(s)


## Concepts

- Contains 3 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/query/structured_search

# Documentation: graphrag/query/structured_search

## Overview

**Path**: `graphrag/query/structured_search`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/query/structured_search/basic_search

# Documentation: graphrag/query/structured_search/basic_search

## Overview

**Path**: `graphrag/query/structured_search/basic_search`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.py**: 3 file(s)


## Concepts

- Contains 3 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/query/structured_search/drift_search

# Documentation: graphrag/query/structured_search/drift_search

## Overview

**Path**: `graphrag/query/structured_search/drift_search`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 6 file(s).

### File Type Breakdown

- **.py**: 6 file(s)


## Concepts

- Contains 6 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/query/structured_search/global_search

# Documentation: graphrag/query/structured_search/global_search

## Overview

**Path**: `graphrag/query/structured_search/global_search`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.py**: 3 file(s)


## Concepts

- Contains 3 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/query/structured_search/local_search

# Documentation: graphrag/query/structured_search/local_search

## Overview

**Path**: `graphrag/query/structured_search/local_search`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.py**: 3 file(s)


## Concepts

- Contains 3 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/storage

# Documentation: graphrag/storage

## Overview

**Path**: `graphrag/storage`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 7 file(s).

### File Type Breakdown

- **.py**: 7 file(s)


## Concepts

- Contains 7 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/tokenizer

# Documentation: graphrag/tokenizer

## Overview

**Path**: `graphrag/tokenizer`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 5 file(s).

### File Type Breakdown

- **.py**: 5 file(s)


## Concepts

- Contains 5 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/utils

# Documentation: graphrag/utils

## Overview

**Path**: `graphrag/utils`
**Purpose**: Utility functions and helpers

## Contents

This folder contains 4 file(s).

### File Type Breakdown

- **.py**: 4 file(s)


## Concepts

- Contains 4 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# graphrag/vector_stores

# Documentation: graphrag/vector_stores

## Overview

**Path**: `graphrag/vector_stores`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 6 file(s).

### File Type Breakdown

- **.py**: 6 file(s)


## Concepts

- Contains 6 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# scripts

# Documentation: scripts

## Overview

**Path**: `scripts`
**Purpose**: Utility scripts

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.sh**: 3 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# tests

# Documentation: tests

## Overview

**Path**: `tests`
**Purpose**: Test files and test fixtures

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.py**: 3 file(s)


## Concepts

- Contains 3 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/fixtures

# Documentation: tests/fixtures

## Overview

**Path**: `tests/fixtures`
**Purpose**: Test fixtures

## Contents

This folder contains 0 file(s).

### File Type Breakdown



## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/fixtures/azure

# Documentation: tests/fixtures/azure

## Overview

**Path**: `tests/fixtures/azure`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.json**: 1 file(s)
- **.yml**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/fixtures/azure/input

# Documentation: tests/fixtures/azure/input

## Overview

**Path**: `tests/fixtures/azure/input`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.txt**: 1 file(s)
- **.md**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/fixtures/min-csv

# Documentation: tests/fixtures/min-csv

## Overview

**Path**: `tests/fixtures/min-csv`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.json**: 1 file(s)
- **.yml**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/fixtures/min-csv/input

# Documentation: tests/fixtures/min-csv/input

## Overview

**Path**: `tests/fixtures/min-csv/input`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.csv**: 1 file(s)
- **.md**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/fixtures/text

# Documentation: tests/fixtures/text

## Overview

**Path**: `tests/fixtures/text`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.json**: 1 file(s)
- **.yml**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/fixtures/text/input

# Documentation: tests/fixtures/text/input

## Overview

**Path**: `tests/fixtures/text/input`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.txt**: 1 file(s)
- **.md**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/fixtures/text/prompts

# Documentation: tests/fixtures/text/prompts

## Overview

**Path**: `tests/fixtures/text/prompts`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.txt**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/integration

# Documentation: tests/integration

## Overview

**Path**: `tests/integration`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.py**: 1 file(s)


## Concepts

- Contains 1 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/integration/cache

# Documentation: tests/integration/cache

## Overview

**Path**: `tests/integration/cache`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/integration/language_model

# Documentation: tests/integration/language_model

## Overview

**Path**: `tests/integration/language_model`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/integration/logging

# Documentation: tests/integration/logging

## Overview

**Path**: `tests/integration/logging`
**Purpose**: Testing related files

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.py**: 3 file(s)


## Concepts

- Contains 3 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/integration/storage

# Documentation: tests/integration/storage

## Overview

**Path**: `tests/integration/storage`
**Purpose**: Testing related files

## Contents

This folder contains 5 file(s).

### File Type Breakdown

- **.py**: 5 file(s)


## Concepts

- Contains 5 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/integration/vector_stores

# Documentation: tests/integration/vector_stores

## Overview

**Path**: `tests/integration/vector_stores`
**Purpose**: Testing related files

## Contents

This folder contains 5 file(s).

### File Type Breakdown

- **.py**: 5 file(s)


## Concepts

- Contains 5 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/notebook

# Documentation: tests/notebook

## Overview

**Path**: `tests/notebook`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/smoke

# Documentation: tests/smoke

## Overview

**Path**: `tests/smoke`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit

# Documentation: tests/unit

## Overview

**Path**: `tests/unit`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.py**: 1 file(s)


## Concepts

- Contains 1 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/config

# Documentation: tests/unit/config

## Overview

**Path**: `tests/unit/config`
**Purpose**: Configuration files

## Contents

This folder contains 7 file(s).

### File Type Breakdown

- **.txt**: 4 file(s)
- **.py**: 3 file(s)


## Concepts

- Contains 3 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/config/fixtures

# Documentation: tests/unit/config/fixtures

## Overview

**Path**: `tests/unit/config/fixtures`
**Purpose**: Test fixtures

## Contents

This folder contains 0 file(s).

### File Type Breakdown



## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/config/fixtures/minimal_config

# Documentation: tests/unit/config/fixtures/minimal_config

## Overview

**Path**: `tests/unit/config/fixtures/minimal_config`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.yaml**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/config/fixtures/minimal_config_missing_env_var

# Documentation: tests/unit/config/fixtures/minimal_config_missing_env_var

## Overview

**Path**: `tests/unit/config/fixtures/minimal_config_missing_env_var`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.yaml**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/config/fixtures/timestamp_dirs

# Documentation: tests/unit/config/fixtures/timestamp_dirs

## Overview

**Path**: `tests/unit/config/fixtures/timestamp_dirs`
**Purpose**: Testing related files

## Contents

This folder contains 0 file(s).

### File Type Breakdown



## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/config/fixtures/timestamp_dirs/20240812-120000

# Documentation: tests/unit/config/fixtures/timestamp_dirs/20240812-120000

## Overview

**Path**: `tests/unit/config/fixtures/timestamp_dirs/20240812-120000`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.txt**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing

# Documentation: tests/unit/indexing

## Overview

**Path**: `tests/unit/indexing`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/cache

# Documentation: tests/unit/indexing/cache

## Overview

**Path**: `tests/unit/indexing/cache`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/graph

# Documentation: tests/unit/indexing/graph

## Overview

**Path**: `tests/unit/indexing/graph`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.py**: 1 file(s)


## Concepts

- Contains 1 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/graph/extractors

# Documentation: tests/unit/indexing/graph/extractors

## Overview

**Path**: `tests/unit/indexing/graph/extractors`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.py**: 1 file(s)


## Concepts

- Contains 1 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/graph/extractors/community_reports

# Documentation: tests/unit/indexing/graph/extractors/community_reports

## Overview

**Path**: `tests/unit/indexing/graph/extractors/community_reports`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/graph/utils

# Documentation: tests/unit/indexing/graph/utils

## Overview

**Path**: `tests/unit/indexing/graph/utils`
**Purpose**: Utility functions and helpers

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/input

# Documentation: tests/unit/indexing/input

## Overview

**Path**: `tests/unit/indexing/input`
**Purpose**: Testing related files

## Contents

This folder contains 4 file(s).

### File Type Breakdown

- **.py**: 4 file(s)


## Concepts

- Contains 4 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/input/data

# Documentation: tests/unit/indexing/input/data

## Overview

**Path**: `tests/unit/indexing/input/data`
**Purpose**: Data files

## Contents

This folder contains 0 file(s).

### File Type Breakdown



## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/input/data/multiple-csvs

# Documentation: tests/unit/indexing/input/data/multiple-csvs

## Overview

**Path**: `tests/unit/indexing/input/data/multiple-csvs`
**Purpose**: Testing related files

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.csv**: 3 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/input/data/multiple-jsons

# Documentation: tests/unit/indexing/input/data/multiple-jsons

## Overview

**Path**: `tests/unit/indexing/input/data/multiple-jsons`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.json**: 2 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/input/data/multiple-txts

# Documentation: tests/unit/indexing/input/data/multiple-txts

## Overview

**Path**: `tests/unit/indexing/input/data/multiple-txts`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.txt**: 2 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/input/data/one-csv

# Documentation: tests/unit/indexing/input/data/one-csv

## Overview

**Path**: `tests/unit/indexing/input/data/one-csv`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.csv**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/input/data/one-json-multiple-objects

# Documentation: tests/unit/indexing/input/data/one-json-multiple-objects

## Overview

**Path**: `tests/unit/indexing/input/data/one-json-multiple-objects`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.json**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/input/data/one-json-one-object

# Documentation: tests/unit/indexing/input/data/one-json-one-object

## Overview

**Path**: `tests/unit/indexing/input/data/one-json-one-object`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.json**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/input/data/one-txt

# Documentation: tests/unit/indexing/input/data/one-txt

## Overview

**Path**: `tests/unit/indexing/input/data/one-txt`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.txt**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/operations

# Documentation: tests/unit/indexing/operations

## Overview

**Path**: `tests/unit/indexing/operations`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.py**: 1 file(s)


## Concepts

- Contains 1 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/operations/chunk_text

# Documentation: tests/unit/indexing/operations/chunk_text

## Overview

**Path**: `tests/unit/indexing/operations/chunk_text`
**Purpose**: Testing related files

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.py**: 3 file(s)


## Concepts

- Contains 3 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/text_splitting

# Documentation: tests/unit/indexing/text_splitting

## Overview

**Path**: `tests/unit/indexing/text_splitting`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/verbs

# Documentation: tests/unit/indexing/verbs

## Overview

**Path**: `tests/unit/indexing/verbs`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.py**: 1 file(s)


## Concepts

- Contains 1 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/verbs/entities

# Documentation: tests/unit/indexing/verbs/entities

## Overview

**Path**: `tests/unit/indexing/verbs/entities`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.py**: 1 file(s)


## Concepts

- Contains 1 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/verbs/entities/extraction

# Documentation: tests/unit/indexing/verbs/entities/extraction

## Overview

**Path**: `tests/unit/indexing/verbs/entities/extraction`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.py**: 1 file(s)


## Concepts

- Contains 1 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/verbs/entities/extraction/strategies

# Documentation: tests/unit/indexing/verbs/entities/extraction/strategies

## Overview

**Path**: `tests/unit/indexing/verbs/entities/extraction/strategies`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.py**: 1 file(s)


## Concepts

- Contains 1 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/verbs/entities/extraction/strategies/graph_intelligence

# Documentation: tests/unit/indexing/verbs/entities/extraction/strategies/graph_intelligence

## Overview

**Path**: `tests/unit/indexing/verbs/entities/extraction/strategies/graph_intelligence`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/indexing/verbs/helpers

# Documentation: tests/unit/indexing/verbs/helpers

## Overview

**Path**: `tests/unit/indexing/verbs/helpers`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/litellm_services

# Documentation: tests/unit/litellm_services

## Overview

**Path**: `tests/unit/litellm_services`
**Purpose**: Testing related files

## Contents

This folder contains 4 file(s).

### File Type Breakdown

- **.py**: 4 file(s)


## Concepts

- Contains 4 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query

# Documentation: tests/unit/query

## Overview

**Path**: `tests/unit/query`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.py**: 1 file(s)


## Concepts

- Contains 1 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/context_builder

# Documentation: tests/unit/query/context_builder

## Overview

**Path**: `tests/unit/query/context_builder`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/data

# Documentation: tests/unit/query/data

## Overview

**Path**: `tests/unit/query/data`
**Purpose**: Data files

## Contents

This folder contains 0 file(s).

### File Type Breakdown



## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/data/defaults

# Documentation: tests/unit/query/data/defaults

## Overview

**Path**: `tests/unit/query/data/defaults`
**Purpose**: Testing related files

## Contents

This folder contains 0 file(s).

### File Type Breakdown



## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/data/defaults/output

# Documentation: tests/unit/query/data/defaults/output

## Overview

**Path**: `tests/unit/query/data/defaults/output`
**Purpose**: Testing related files

## Contents

This folder contains 0 file(s).

### File Type Breakdown



## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/data/defaults/output/20240812-120000

# Documentation: tests/unit/query/data/defaults/output/20240812-120000

## Overview

**Path**: `tests/unit/query/data/defaults/output/20240812-120000`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.txt**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/data/defaults/output/20240812-121000

# Documentation: tests/unit/query/data/defaults/output/20240812-121000

## Overview

**Path**: `tests/unit/query/data/defaults/output/20240812-121000`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.txt**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/data/empty

# Documentation: tests/unit/query/data/empty

## Overview

**Path**: `tests/unit/query/data/empty`
**Purpose**: Testing related files

## Contents

This folder contains 0 file(s).

### File Type Breakdown



## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/data/empty/something-else

# Documentation: tests/unit/query/data/empty/something-else

## Overview

**Path**: `tests/unit/query/data/empty/something-else`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.txt**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/data/hidden

# Documentation: tests/unit/query/data/hidden

## Overview

**Path**: `tests/unit/query/data/hidden`
**Purpose**: Testing related files

## Contents

This folder contains 0 file(s).

### File Type Breakdown



## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/data/hidden/output

# Documentation: tests/unit/query/data/hidden/output

## Overview

**Path**: `tests/unit/query/data/hidden/output`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **no extension**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/data/hidden/output/.another

# Documentation: tests/unit/query/data/hidden/output/.another

## Overview

**Path**: `tests/unit/query/data/hidden/output/.another`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.txt**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/data/hidden/output/20240812-120000

# Documentation: tests/unit/query/data/hidden/output/20240812-120000

## Overview

**Path**: `tests/unit/query/data/hidden/output/20240812-120000`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.txt**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/data/hidden/output/20240812-121000

# Documentation: tests/unit/query/data/hidden/output/20240812-121000

## Overview

**Path**: `tests/unit/query/data/hidden/output/20240812-121000`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.txt**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/data/non-numeric

# Documentation: tests/unit/query/data/non-numeric

## Overview

**Path**: `tests/unit/query/data/non-numeric`
**Purpose**: Testing related files

## Contents

This folder contains 0 file(s).

### File Type Breakdown



## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/data/non-numeric/output

# Documentation: tests/unit/query/data/non-numeric/output

## Overview

**Path**: `tests/unit/query/data/non-numeric/output`
**Purpose**: Testing related files

## Contents

This folder contains 0 file(s).

### File Type Breakdown



## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/data/non-numeric/output/20240812-120000

# Documentation: tests/unit/query/data/non-numeric/output/20240812-120000

## Overview

**Path**: `tests/unit/query/data/non-numeric/output/20240812-120000`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.txt**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/data/non-numeric/output/20240812-121000

# Documentation: tests/unit/query/data/non-numeric/output/20240812-121000

## Overview

**Path**: `tests/unit/query/data/non-numeric/output/20240812-121000`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.txt**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/data/non-numeric/output/something-else

# Documentation: tests/unit/query/data/non-numeric/output/something-else

## Overview

**Path**: `tests/unit/query/data/non-numeric/output/something-else`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.txt**: 1 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/input

# Documentation: tests/unit/query/input

## Overview

**Path**: `tests/unit/query/input`
**Purpose**: Testing related files

## Contents

This folder contains 1 file(s).

### File Type Breakdown

- **.py**: 1 file(s)


## Concepts

- Contains 1 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/query/input/retrieval

# Documentation: tests/unit/query/input/retrieval

## Overview

**Path**: `tests/unit/query/input/retrieval`
**Purpose**: Testing related files

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/unit/utils

# Documentation: tests/unit/utils

## Overview

**Path**: `tests/unit/utils`
**Purpose**: Utility functions and helpers

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.py**: 3 file(s)


## Concepts

- Contains 3 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/verbs

# Documentation: tests/verbs

## Overview

**Path**: `tests/verbs`
**Purpose**: Testing related files

## Contents

This folder contains 14 file(s).

### File Type Breakdown

- **.py**: 14 file(s)


## Concepts

- Contains 14 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# tests/verbs/data

# Documentation: tests/verbs/data

## Overview

**Path**: `tests/verbs/data`
**Purpose**: Data files

## Contents

This folder contains 9 file(s).

### File Type Breakdown

- **.parquet**: 9 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Test files are executed by test runner (pytest, jest, etc.)
- Tests validate functionality of corresponding source files


---
*Generated by Repository Book Generator*


---


# unified-search-app

# Documentation: unified-search-app

## Overview

**Path**: `unified-search-app`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 5 file(s).

### File Type Breakdown

- **.md**: 1 file(s)
- **no extension**: 1 file(s)
- **.yml**: 1 file(s)
- **.lock**: 1 file(s)
- **.toml**: 1 file(s)


## Concepts

- **README.md**: Documentation and overview
- **Dockerfile**: Container configuration
- **pyproject.toml**: Python project configuration


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# unified-search-app/app

# Documentation: unified-search-app/app

## Overview

**Path**: `unified-search-app/app`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 4 file(s).

### File Type Breakdown

- **.py**: 4 file(s)


## Concepts

- Contains 4 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# unified-search-app/app/knowledge_loader

# Documentation: unified-search-app/app/knowledge_loader

## Overview

**Path**: `unified-search-app/app/knowledge_loader`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 3 file(s).

### File Type Breakdown

- **.py**: 3 file(s)


## Concepts

- Contains 3 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# unified-search-app/app/knowledge_loader/data_sources

# Documentation: unified-search-app/app/knowledge_loader/data_sources

## Overview

**Path**: `unified-search-app/app/knowledge_loader/data_sources`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 6 file(s).

### File Type Breakdown

- **.py**: 6 file(s)


## Concepts

- Contains 6 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# unified-search-app/app/rag

# Documentation: unified-search-app/app/rag

## Overview

**Path**: `unified-search-app/app/rag`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 2 file(s).

### File Type Breakdown

- **.py**: 2 file(s)


## Concepts

- Contains 2 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# unified-search-app/app/state

# Documentation: unified-search-app/app/state

## Overview

**Path**: `unified-search-app/app/state`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 4 file(s).

### File Type Breakdown

- **.py**: 4 file(s)


## Concepts

- Contains 4 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# unified-search-app/app/ui

# Documentation: unified-search-app/app/ui

## Overview

**Path**: `unified-search-app/app/ui`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 7 file(s).

### File Type Breakdown

- **.py**: 7 file(s)


## Concepts

- Contains 7 Python module(s)
- **__init__.py**: Python package initialization


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# unified-search-app/images

# Documentation: unified-search-app/images

## Overview

**Path**: `unified-search-app/images`
**Purpose**: Supporting files and code for the application

## Contents

This folder contains 4 file(s).

### File Type Breakdown

- **.png**: 4 file(s)


## Concepts

No specific concepts identified for this folder.


## Flows

- Files in this folder support the overall application functionality


---
*Generated by Repository Book Generator*


---


# End of Documentation

---
*Generated by Repository Book Generator*
