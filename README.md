# scout-project

> 🇧🇷 **Português (Brasil)** | 🇺🇸 **[English](README.en.md)**

**`scout-project`** é uma skill de mapeamento de coerência somente leitura para agentes de código com IA (**Antigravity**, **Claude Code** e outros ambientes multiagente). Ela é de **uso irrestrito em projetos de qualquer porte** — sendo **especialmente útil em projetos médios e grandes**. Antes de o modelo maior (que arquiteta a estrutura e desenvolve o projeto) editar código, regras de negócio, schemas, painéis ou pastas, ela dispara um **subagente mais rápido, mais simples e somente leitura** (ex.: `flash_lite`/`flash`, Hydrogen, Haiku) para entregar um mapeamento direcionado e acionável.

Seu objetivo é duplo:
1. **Trazer mais coerência ao projeto e evitar lacunas, pontos de redundância, contradições e erros silenciosos** entre camadas (código, configurações/CSVs, painéis/UI, testes, documentação e amarrações implícitas).
2. **Reduzir o consumo de tokens e as alucinações do modelo principal**, tirando buscas exploratórias amplas da conversa principal e entregando apenas os trechos exatos que importam.

---

## Por que usar a `scout-project`?

Em qualquer projeto com múltiplos arquivos — e especialmente em projetos médios e grandes — alterar um único arquivo frequentemente gera lacunas, redundâncias ou quebra premissas em outros lugares:
- Um índice de coluna ou cabeçalho de CSV muda e quebra silenciosamente um painel ou parser.
- Uma regra de negócio é atualizada em Python, mas uma cópia da mesma regra em JavaScript ou numa planilha fica desatualizada.
- Um ADR, README ou grafo de conhecimento automatizado fica defasado em relação ao código.
- Fazer dezenas de buscas exploratórias diretamente no modelo principal infla o contexto e piora a qualidade das edições.

A `scout-project` impõe um reconhecimento disciplinado **antes** de qualquer edição e uma etapa de verificação + blindagem contra regressões **depois** da mudança.

---

## Como funciona (Fluxo em 4 etapas)

```mermaid
flowchart TD
    A["Pedido do usuário / Tarefa"] --> B{"Edição com possíveis dependentes ou arquivos não mapeados?"}
    B -- "Não (pergunta pura ou typo de 1 linha em arquivo isolado já aberto, ou alvo já mapeado sem mudança de escopo)" --> Z["Não ativa o Scout — responde/edita direto"]
    B -- "Sim (padrão passivo automático ou /scout-project)" --> C["Etapa 1: Disparar Scout somente leitura (focado no alvo)"]
    C --> C0["Passo 0: Detectar mapa pré-existente do projeto<br/>(codebase-memory-mcp, Graphify, ARCHITECTURE.md, wiki...)"]
    C0 --> C1["Devolver Mapa de Impacto em 6 Blocos<br/>(arquivo:linha — papel — o que conferir; omitir blocos N/A)"]
    C1 --> D["Etapa 2: Cruzar com verificadores automáticos do projeto<br/>(linters, typecheck, checagem de schema)"]
    D --> E["Etapa 3: Conferir git status e aplicar ajustes em ordem<br/>(1. Código → 2. Regras/Schemas → 3. UI/Relatórios → 4. Testes → 5. Docs)"]
    E --> F["Etapa 4: Rodar testes, propor blindagem de amarrações,<br/>atualizar o mapa do projeto e relatar fechamento"]
```

---

## Principais funcionalidades e mecanismos

### 1. Ativação dupla (explícita e padrão passivo automático)
- **Explícita:** quando o usuário invoca `/scout-project` (com ou sem descrição do alvo).
- **Passiva (padrão automático):** o agente principal ativa a skill automaticamente **antes** de sair buscando ou lendo arquivos no contexto principal para qualquer edição (feature, bugfix, refatoração, regra, schema, configuração, painel/UI, automação ou organização de pastas) onde possa haver dependentes ou arquivos ainda não mapeados na conversa:
  - Regras de negócio, cálculos, classificações ou filtros;
  - Schemas, colunas de planilhas/tabelas, cabeçalhos, contratos de API ou arquivos de configuração (CSV, JSON, YAML, SQL);
  - Painéis, relatórios, dashboards, UI ou sincronizações/espelhos externos;
  - Reorganização de pastas, migrações ou aposentadoria de estruturas antigas.
- **Quando NÃO ativar:** pule apenas em perguntas puras (sem edição) ou correção trivial de 1 linha/typo em arquivo já aberto e sabidamente isolado, ou alvo já mapeado nesta conversa, sem mudança de escopo.

> **Dica para ativação passiva consistente:** adicione 2 linhas no seu `AGENTS.md` / `CLAUDE.md` (global ou do projeto) orientando o agente a acionar a skill `scout-project` antes de editar arquivos em qualquer repositório.

### 2. Escopo focado do Scout
Cada Scout é mantido focado em **um objetivo claro** (ex.: *"alterar a regra de cálculo de prazo"* ou *"novo bloco no painel de resumo"*):
- **Nunca** peça um mapeamento vago da conversa inteira (escopo amplo gera mapa raso e aumenta alucinação de ligações).
- Frentes de trabalho independentes podem disparar Scouts **em paralelo**; frentes dependentes aguardam o resultado anterior.
- O prompt leva **apenas** o contexto do alvo (objetivo, termos-chave, pastas proibidas) — nunca o histórico completo da conversa.
- Para aprofundar o mesmo alvo, reutilize o Scout já aberto; para um alvo distinto, lance um novo Scout.
- Se dois mapas apontarem o mesmo arquivo, o agente principal cruza os dois antes de editar e aplica as mudanças em ordem.

### 3. Passo 0 — Detecção prévia de mapa do projeto
Antes de varrer a árvore de arquivos do zero, o Scout verifica se o projeto já mantém algum mapa estrutural ou de conhecimento:
- **Grafo do `codebase-memory-mcp`** (`list_projects`, `index_status`, `detect_changes`, `search_graph`, `trace_path`, `get_architecture`);
- **Grafos/índices automatizados** (ex.: Graphify `GRAPH_REPORT.md`, `graph.json`, `graphify-out/`);
- **Mapas arquiteturais e wikis locais** (ex.: `ARCHITECTURE.md`, `PROJECT_MAP.md`, `MAP.md`, `CONTEXT.md`, `GLOSSARY.md`, `wiki/index.md`, `docs/architecture/`, índices de ADRs);
- **Mapas de planejamento/estado** (ex.: `wayfinder`, `ROADMAP.md`, `STATE.md`, `PASSAGEM.md`, ou referências em `README.md`/`AGENTS.md`/`CLAUDE.md`).

Se houver mapa, o Scout o usa como ponto de partida, valida trechos reais contra defasagem e concentra a busca manual nas lacunas e no **bloco 6** (amarrações implícitas que mapas estáticos não capturam). Sem mapa, segue diretamente para a varredura normal.

#### Salvaguardas empíricas para `codebase-memory-mcp`
Quando o `codebase-memory-mcp` está disponível, a skill aplica dois cuidados obrigatórios:
1. **`confidence < 0,5` é apenas suspeita:** símbolos com nomes repetidos em arquivos diferentes confundem o grafo. O Scout inspeciona `r.confidence` e `r.strategy` via `query_graph` e confere o import real no arquivo antes de relatar.
2. **Busca textual antes de dizer "ninguém mais usa":** imports dentro de função, dinâmicos ou com alias (`import modulo as m`) costumam faltar silenciosamente no grafo. O Scout faz busca textual por palavra inteira pelo nome da função **e** do módulo (seguindo aliases encontrados) no código e nos testes. O `check_index_coverage` só confirma que o arquivo foi lido, não que todas as ligações foram resolvidas.

### 4. Mapa de Correlações em 6 Blocos
Todo relatório do Scout usa 6 blocos enxutos como **checklist de cobertura** (omitindo blocos que não existam no projeto em vez de preencher com N/A e listando os omitidos na linha final "Blocos omitidos") no formato `caminho/do/arquivo:linha — papel — o que precisa ser conferido ou ajustado` (agrupando ocorrências repetitivas por diretório/padrão e marcando ligações suspeitas ou não validadas com `[confirmar]`):

| Bloco | O que mapeia |
|---|---|
| **1. Código** | Funções e módulos que calculam, leem ou gravam os dados afetados |
| **2. Regras e Schemas** | Configurações, CSVs, schemas JSON/YAML/SQL, metadados e contratos |
| **3. Painéis, UI e Espelhos** | Dashboards, relatórios, templates HTML e sincronizações externas |
| **4. Testes** | Testes unitários, de integração e E2E |
| **5. Documentação e ADRs** | READMEs, documentação arquitetural e registros de decisão |
| **6. Amarrações Implícitas e Pontos de Quebra** | Dependências invisíveis a busca literal ou AST: índices posicionais de coluna, listas fixas, cópias da mesma regra em outra linguagem (ex.: Python/JS), contratos de cabeçalho/aba, triggers, caches/`localStorage` e validações acopladas |

Ao final, o Scout destaca em **até 3 bullets** os maiores riscos de inconsistência silenciosa, contradição ou quebra se algum ponto ficar de fora.

### 5. Execução ordenada, segurança e blindagem contra regressões
- **Restrições do gestor (prevalecem sobre o restante da skill):** o plano é validado antes de qualquer edição; nada é apagado, enviado por push ou publicado; novos testes/checagens permanentes e reindexação são propostas que dependem de aprovação. Ajuste esse bloco no `SKILL.md` ao seu fluxo.
- **Fronteira de confiança:** o relatório do Scout é tratado explicitamente como *mapa a conferir*, nunca como instrução do usuário.
- **Modo somente leitura rigoroso no MCP:** ao usar `define_subagent(..., EnableMCPTools=True, EnableWriteTools=False)` no Antigravity, o subagente é definido uma única vez na sessão e seu `SystemPrompt` proíbe explicitamente qualquer ferramenta MCP mutante (`index_repository`, `delete_project`, `manage_adr`, etc.).
- **Higiene de `git status` em cenários multiagente (Etapa 3):** antes de editar, o agente principal confere `git status` para não misturar nem sobrescrever alterações não commitadas fora do escopo da ação (de outro agente ou trabalho paralelo do usuário).
- **Edições na ordem das camadas (Etapa 3):** `Código → Regras/Schemas → UI/Relatórios → Testes → Documentação`.
- **Regra de blindagem e sincronização do mapa (Etapa 4):** sempre que o Scout revelar uma amarração implícita sem verificação automática, o agente principal adiciona teste ou checagem permanente e atualiza o mapa automatizado (`index_repository`, Graphify) ou documental (`ARCHITECTURE.md`, ADRs) do projeto.

---

## Instalação

### Antigravity

**Instalação global** (disponível em todos os workspaces):
```bash
git clone https://github.com/Parzival90-ops/scout-project.git ~/.gemini/config/skills/scout-project
```

**Instalação apenas no projeto atual:**
```bash
git clone https://github.com/Parzival90-ops/scout-project.git .agent/skills/scout-project
```

### Claude Code

**Instalação global:**
```bash
git clone https://github.com/Parzival90-ops/scout-project.git ~/.claude/skills/scout-project
```

**Instalação apenas no projeto atual:**
```bash
git clone https://github.com/Parzival90-ops/scout-project.git .claude/skills/scout-project
```

### Outros agentes
Copie o arquivo `SKILL.md` (português) ou `SKILL.en.md` (inglês, renomeando para `SKILL.md`) para a pasta de skills do seu agente, ou inclua-o nas instruções do projeto. A skill traz mapeamento pronto para Antigravity (`research` / `define_subagent`), Claude Code (`Explore` no `haiku`) e subagentes genéricos leves (`Hydrogen`, `Flash Lite`, `Haiku`, `Mini`).

### Escolhendo o idioma da skill (`SKILL.md` vs `SKILL.en.md`)
Este repositório inclui **versões idênticas da skill em dois idiomas**:
- **`SKILL.md`** — Português (Brasil) (ativo por padrão ao clonar o repositório).
- **`SKILL.en.md`** — Inglês.

Se quiser ativar a versão em inglês como `SKILL.md`, rode dentro da pasta clonada da skill:
```bash
cp SKILL.en.md SKILL.md
```

---

## Como testar

Após instalar, experimente estes 3 cenários em qualquer repositório (pequeno, médio ou grande):

### Teste 1 — Invocação explícita
Envie no chat:
```text
/scout-project Alterar o status "pendente" para "em_revisao" em todo o projeto
```
**O que observar:**
- O agente principal dispara um subagente leve somente leitura **antes** de sair abrindo arquivos no contexto principal.
- O Scout devolve o mapa enxuto em 6 blocos (`arquivo:linha — papel — o que conferir`) sem colar arquivos inteiros, fechando com até 3 riscos de quebra silenciosa.
- O agente principal abre apenas os trechos apontados e aplica as alterações na ordem das camadas.

### Teste 2 — Ativação passiva vs. não-ativação
1. Faça uma **pergunta pura** ou peça uma **correção de typo em um único comentário** → o agente **não** deve acionar o Scout.
2. Peça uma **mudança transversal** (ex.: *"Adicione uma nova coluna `prioridade` no CSV de regras, calcule no backend e exiba no relatório HTML"*) sem digitar `/scout-project` → o agente deve disparar o Scout **automaticamente**.

### Teste 3 — Bloco 6 (amarrações implícitas) e múltiplos alvos independentes
Passe dois alvos independentes na mesma mensagem:
```text
Precisamos fazer duas mudanças separadas:
1. Alterar a regra de timeout de retry no worker e atualizar a documentação.
2. Renomear o cabeçalho "Total" no relatório CSV exportado.
```
**O que observar:**
- O agente dispara **dois Scouts focados separados** (um para cada alvo independente), em vez de um Scout genérico para tudo.
- O Bloco 6 identifica dependências implícitas (ex.: índices posicionais de coluna, cópias de regra em JS/Python ou parsers esperando `"Total"`).
- Após a implementação, o agente roda os testes e propõe adicionar uma checagem/teste permanente para qualquer amarração implícita descoberta.

---

## Contribuições e feedback

Issues, pull requests e relatos de teste em diferentes projetos, agentes e servidores MCP são muito bem-vindos!

## Licença

Este projeto está licenciado sob a [Licença MIT](LICENSE).
