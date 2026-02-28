# Source Code Directory

This directory will contain the implementation of the multi-agent AI system for evidence-grounded treatment comparison.

## Planned Architecture

### Agent Modules (`/agents/`)

```
agents/
├── planner_agent.py          # Query decomposition into structured checklist
├── retrieval_agent.py        # Curated corpus search
├── extraction_agent.py       # Structured schema population
├── memory_module.py          # Persistent evidence store with provenance
├── verifier_agent.py         # Citation audit and claim validation
└── response_generator.py     # Output synthesis with uncertainty
```

### Core Infrastructure (`/core/`)

```
core/
├── orchestrator.py           # Agent coordination and workflow management
├── schema.py                 # Structured evidence schema definitions
├── prompts.py                # LLM prompt templates
└── utils.py                  # Shared utilities
```

### Configuration (`/config/`)

```
config/
├── agent_config.yaml         # Agent-specific parameters
├── schema_config.yaml        # Field definitions and validation rules
└── llm_config.yaml           # LLM API settings (model, temperature, etc.)
```

### Memory & Storage (`/memory/`)

```
memory/
├── evidence_store.py         # JSON-based memory implementation
├── citation_index.py         # Source provenance tracking
└── query_cache.py            # Cross-query consistency
```

## Technical Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Agent Orchestration** | LangChain / Custom Python | Coordinate agent workflow |
| **LLM API** | OpenAI GPT-4 / Anthropic Claude | Natural language reasoning |
| **Memory Store** | JSON + Pydantic validation | Structured evidence storage |
| **Retrieval** | sentence-transformers | Embedding-based corpus search |
| **Schema Validation** | Pydantic / JSON Schema | Enforce extraction consistency |

## Development Status

| Module | Status | Timeline |
|--------|--------|----------|
| Schema definitions | ✅ Complete | Week 3 |
| Planner agent | ⏳ Pending | Week 4-5 |
| Retrieval agent | ⏳ Pending | Week 5-6 |
| Extraction agent | ⏳ Pending | Week 6-7 |
| Memory module | ⏳ Pending | Week 7-8 |
| Verifier agent | ⏳ Pending | Week 8-9 |
| Response generator | ⏳ Pending | Week 9-10 |
| Integration & testing | ⏳ Pending | Week 10-12 |

## Installation (Future)

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure API keys
cp .env.example .env
# Edit .env with your OpenAI/Anthropic API key

# Run tests
pytest tests/
```

## Usage Example (Planned)

```python
from agents.orchestrator import MultiAgentOrchestrator

# Initialize system
system = MultiAgentOrchestrator(
    corpus_path="data/curated-corpus/",
    schema_path="config/schema_config.yaml"
)

# Run query
query = "Compare ORR and PFS for tisagenlecleucel vs axicabtagene ciloleucel in R/R DLBCL"
result = system.run(query)

# Output includes:
# - Comparison table
# - Narrative synthesis
# - Citations with provenance
# - Uncertainty statements
# - Audit log
```

## Design Principles

1. **Modularity**: Each agent is independently testable
2. **Transparency**: All reasoning steps logged
3. **Verification**: Citation audit before output generation
4. **Consistency**: Memory ensures cross-query alignment
5. **Failure Handling**: Explicit error categorization and recovery

## Key Dependencies (Provisional)

```
langchain>=0.1.0
openai>=1.0.0
anthropic>=0.7.0
sentence-transformers>=2.2.0
pydantic>=2.0.0
pytest>=7.0.0
python-dotenv>=1.0.0
```

---

**Status**: Architecture designed; implementation in progress  
**Last Updated**: February 2026
