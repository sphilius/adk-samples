# Claude Development Guide for ADK Samples

This document provides an overview of the ADK Samples repository for developers working on this project using Claude Code.

---

## Project Overview

**Project Name:** Agent Development Kit (ADK) Samples
**Repository:** https://github.com/google/adk-samples
**License:** Apache 2.0
**Status:** Active Development
**Main Branch:** main

### Purpose

This is an official Google repository providing **11 ready-to-use agent samples** built on top of the [Agent Development Kit (ADK)](https://github.com/google/adk-python). The project serves as:

- A collection of functional starting points for building AI agents
- Demonstration of various agent patterns, complexities, and use cases
- Educational resource for learning agent development with the ADK
- Production-ready templates for common use cases across different industries

**Important Notes:**
- Built and tested using Google models on Vertex AI
- **Not an officially supported Google product**
- Intended for demonstration purposes, not production use
- Community-driven with regular contributions and maintenance

---

## Repository Structure

```
adk-samples/
├── agents/                          # Main directory containing all agent samples
│   ├── README.md                    # Agent catalog and usage guide
│   ├── RAG/                         # Retrieval Augmented Generation example
│   ├── academic-research/           # Academic research agent
│   ├── brand-search-optimization/   # Retail e-commerce agent
│   ├── customer-service/            # Customer service for home & garden retail
│   ├── data-science/                # Multi-agent data analysis system
│   ├── financial-advisor/           # Financial analysis agent
│   ├── fomc-research/               # FOMC market research agent
│   ├── llm-auditor/                 # LLM response verification agent
│   ├── marketing-agency/            # Marketing campaign agent
│   ├── personalized-shopping/       # E-commerce recommendation agent
│   └── travel-concierge/            # Travel planning assistant
├── README.md                        # Main repository documentation
├── CONTRIBUTING.md                  # Contribution guidelines
├── LICENSE                          # Apache 2.0 License
└── CLAUDE.md                        # This file
```

### Standard Agent Directory Structure

Each agent follows this consistent pattern for discoverability and maintainability:

```
agent-name/
├── agent_name/                      # Core agent code (underscore naming per Poetry conventions)
│   ├── __init__.py                  # Package initialization
│   ├── agent.py                     # Main agent logic and configuration
│   ├── prompt.py                    # Agent prompts and instructions
│   ├── tools/                       # Custom tools directory (if applicable)
│   │   └── *.py                     # Individual tool implementations
│   ├── sub_agents/                  # Sub-agent definitions (for multi-agent systems)
│   │   ├── sub_agent_1/
│   │   │   ├── agent.py
│   │   │   ├── prompt.py
│   │   │   └── tools/
│   │   └── sub_agent_N/
│   └── shared_libraries/            # Shared helper functions across agents
├── deployment/                      # Deployment scripts for Vertex AI Agent Engine
│   └── deploy.py                    # Deployment automation
├── eval/                            # Evaluation framework and test data
│   ├── test_eval.py                 # Evaluation scripts
│   └── data/                        # Test datasets and evaluation data
├── tests/                           # Unit and integration tests
│   └── test_*.py                    # Test files
├── .env.example                     # Environment variable template
├── pyproject.toml                   # Poetry project configuration
├── README.md                        # Agent-specific documentation
└── *_architecture.png               # Architecture diagram
```

---

## Agent Samples Summary

### Overview Table

| Agent | Vertical | Complexity | Type | Key Features |
|-------|----------|-----------|------|--------------|
| **Brand Search Optimization** | Retail | Easy | Multi-Agent | BigQuery, Custom tools, Evaluation, Computer use |
| **Customer Service (Cymbal)** | Retail | Advanced | Single-Agent | Custom tools, Async, External systems, Multimodal |
| **Data Science** | Horizontal | Advanced | Multi-Agent | NL2SQL, NL2Py, BigQuery ML, Function tools |
| **FOMC Research** | Financial | Advanced | Multi-Agent | Video analysis, Summarization, Report generation |
| **LLM Auditor** | Horizontal | Easy | Multi-Agent | Gemini with Google Search, Multi-agent workflow |
| **Personalized Shopping** | E-commerce | Easy | Single-Agent | Product recommendations, Web environment, Search |
| **RAG (Vertex AI Retrieval)** | Horizontal | Intermediate | Single-Agent | RAG engine, Document Q&A with citations |
| **Travel Concierge** | Travel | Advanced | Multi-Agent | Custom tools, Dynamic instructions, Updatable context |
| **Financial Advisor** | Financial | Advanced | Multi-Agent | Data analysis tools, Specialized sub-agents |
| **Marketing Agency** | Marketing | Advanced | Multi-Agent | Multi-agent coordination, Campaign management |
| **Academic Research** | Education | Advanced | Multi-Agent | Web search, Research tools, Citation management |

### Complexity Levels

- **Easy (2 agents)**: Good starting points with simpler patterns, suitable for learning
- **Intermediate (1 agent)**: Moderate complexity with advanced features like RAG
- **Advanced (8 agents)**: Production-grade examples with multi-agent systems, specialized tools, and complex workflows

---

## What's Been Done (Development Progress)

### ✅ Completed

1. **Core Repository Structure**
   - 11 fully functional agent samples across various industries
   - Consistent directory structure across all agents
   - Well-documented templates for new agent development

2. **Documentation**
   - Comprehensive README at repository root
   - Detailed `agents/README.md` with categorization and usage guide
   - Individual `README.md` files for each of the 11 agents (13 total markdown documentation files)
   - Contributing guidelines in `CONTRIBUTING.md`
   - Architecture diagrams for each agent
   - Example `.env.example` files for environment configuration

3. **Development Infrastructure**
   - Poetry configuration (`pyproject.toml`) for dependency management
   - Standard dependencies: `google-adk`, `google-cloud-aiplatform`, `google-genai`, `pydantic`, `python-dotenv`
   - Test directories and evaluation frameworks in place
   - Deployment scripts for Vertex AI Agent Engine

4. **Agent Implementations**
   - All 11 agents fully implemented and tested
   - Mix of single-agent and multi-agent systems
   - Various tool types: custom tools, function tools, agent tools
   - Advanced features: RAG, NL2SQL, NL2Py, video analysis, computer use, async operations

5. **Code Quality**
   - Multiple recent commits focusing on improvements (capitalized values, env updates, prompt refinements)
   - Active maintenance with regular pull request merges
   - 94+ merged pull requests from multiple contributors

### 🔄 Recently Improved (Last 5 Commits)

1. **Environment Configuration** - Updated `.env.example` files across agents
2. **Prompt Refinement** - Updated financial advisor prompts and documentation
3. **Code Consistency** - Capitalized values across configurations
4. **Bug Fixes** - Fix for brand-search-optimization import error
5. **Documentation Updates** - README and documentation improvements

---

## What's Working ✅

1. **Repository Structure & Organization**
   - Clear, consistent directory structure makes agents easy to discover and work with
   - Standardized patterns reduce cognitive load when switching between agents
   - Well-organized sub-agent definitions for multi-agent systems

2. **Documentation Quality**
   - Comprehensive guides for setup and usage
   - Step-by-step instructions for running agents locally
   - Deployment documentation for Vertex AI
   - Architecture diagrams provide visual understanding

3. **Diverse Use Cases**
   - Covers major verticals: Retail, Finance, Travel, Education, E-commerce, Marketing
   - Demonstrates various agent patterns: single-agent, multi-agent, RAG-based
   - Shows wide range of capabilities: web search, video analysis, database queries, custom tools

4. **Developer Experience**
   - ADK integration is smooth with consistent patterns
   - Poetry-based dependency management works well
   - Environment-based configuration is secure and flexible
   - Clear getting started instructions

5. **Community & Maintenance**
   - Active development with regular merges from community contributors
   - Multiple maintainers from Google and community
   - Issue tracking and bug fixes being addressed regularly

---

## What Needs Work / Known Limitations ⚠️

1. **Deployment Coverage**
   - Only some agents have complete deployment scripts
   - Deployment documentation could be more detailed for some agents
   - Cloud setup requirements vary and could be more clearly documented

2. **Testing Coverage**
   - While agents have test directories and evaluation frameworks, not all agents have comprehensive test coverage
   - Some agents may lack integration tests
   - Evaluation data availability varies across agents

3. **Customization Guidance**
   - Each agent's README explains customization, but a unified customization guide would help
   - Example: How to swap models, integrate with different backends, modify tools

4. **Production Readiness Clarity**
   - README emphasizes these are demo samples, but could be clearer about what changes needed for production use
   - Security considerations not explicitly documented
   - Performance and scaling guidance is limited

5. **API/Model Flexibility**
   - Agents are optimized for Google models on Vertex AI
   - Documentation mentions other models can be used but lacks detailed examples
   - Some advanced features (video analysis) may be tied to specific APIs

6. **Documentation Gaps**
   - CLAUDE.md was missing (now created)
   - High-level architecture diagram for entire repository would help
   - Roadmap/future direction not documented
   - Best practices guide for extending/modifying agents could be more detailed

---

## Next Steps & Recommendations

### Short-term (1-2 weeks)

1. **Documentation Enhancements**
   - Add this CLAUDE.md to main branch
   - Create a "ROADMAP.md" documenting planned improvements
   - Add a "CUSTOMIZATION_GUIDE.md" with patterns for modifying agents

2. **Test Coverage**
   - Audit test coverage across all agents
   - Create shared test utilities/fixtures for common patterns
   - Add integration tests for deployment scripts

3. **Examples & Tutorials**
   - Create step-by-step tutorials for most popular agents
   - Add video walkthrough links to README
   - Create example modifications showing how to customize agents

### Medium-term (1-2 months)

1. **Standardization**
   - Create a shared `libs/` or `common/` directory for reusable components
   - Develop standardized tool templates
   - Create shared evaluation framework

2. **Production Readiness**
   - Document production deployment checklist
   - Add security hardening guide
   - Include performance benchmarks
   - Create migration guide from samples to production

3. **Model & API Flexibility**
   - Add examples using non-Google models (OpenAI, Anthropic, etc.)
   - Create abstraction layer for model selection
   - Document trade-offs between different model choices

### Long-term (3+ months)

1. **Testing & Quality**
   - Implement CI/CD pipeline for all agents
   - Add automated testing on multiple Python versions
   - Create performance regression testing

2. **Advanced Features**
   - Create agent composition patterns for combining samples
   - Add agent-to-agent communication examples
   - Create marketplace/registry of custom tools

3. **Community**
   - Establish contribution templates
   - Create agent development kit/scaffolding tool
   - Set up discussion forums for community contributions

---

## Development Workflow

### Working on an Agent

1. **Navigate to agent directory**: `cd agents/<agent-name>`
2. **Install dependencies**: `poetry install`
3. **Copy environment template**: `cp .env.example .env` and fill in values
4. **Run locally**:
   - CLI: `adk run <agent-name>/`
   - Web UI: `adk web`
5. **Test changes**: `pytest tests/` or `python eval/test_eval.py`
6. **Deploy**: Use scripts in `deployment/` directory

### Git Workflow (Current Branch)

Current development branch: `claude/add-project-documentation-01Tg7MHHqVerMQNkwpeSV231`

- All new changes should be committed to this branch
- Use clear, descriptive commit messages
- Reference issues/PRs when relevant

### Code Style & Standards

- Follow Python PEP 8
- Use type hints where applicable
- Add docstrings to functions and classes
- Maintain consistent naming: directories use dashes (`agent-name`), Python packages use underscores (`agent_name`)
- Keep agent-specific code in agent directories, share common code appropriately

---

## Key Dependencies

### Core Dependencies
- `google-adk >= 0.0.2` - Agent Development Kit
- `google-cloud-aiplatform[adk, agent-engines]` - Vertex AI integration
- `google-genai` - Generative AI API
- `pydantic` - Data validation
- `python-dotenv` - Environment management

### Optional Dependencies
- `pytest` - Testing framework
- Various specialized libraries depending on agent (BigQuery, video libs, etc.)

---

## Resources & References

- **ADK Documentation**: https://google.github.io/adk-docs/
- **ADK Repository**: https://github.com/google/adk-python
- **Google Cloud Vertex AI**: https://cloud.google.com/vertex-ai
- **Contributing**: See [CONTRIBUTING.md](CONTRIBUTING.md)

---

## Questions & Troubleshooting

### Common Issues

1. **Import Errors**
   - Ensure Poetry dependencies are installed: `poetry install`
   - Check that you're running from correct directory
   - Verify Python version is 3.9+

2. **Environment Variables**
   - Copy `.env.example` to `.env`
   - Fill in all required variables
   - Load into shell: `source .env` or `set -o allexport; . .env; set +o allexport`

3. **Cloud Setup**
   - Verify Google Cloud credentials are configured
   - Ensure required APIs are enabled in your project
   - Check that service account has necessary permissions

4. **Deployment Issues**
   - Review deployment README in each agent's `deployment/` directory
   - Ensure bucket and project settings are correct
   - Check cloud storage and compute permissions

### Getting Help

- Check individual agent README files
- Review issues on GitHub: https://github.com/google/adk-samples/issues
- Refer to ADK documentation
- Check agent-specific evaluation and test files for usage examples

---

## Summary

The ADK Samples repository is a mature, well-maintained collection of 11 functional agent examples covering diverse use cases and complexity levels. The project excels in documentation, structure, and diversity of implementations. Key areas for improvement focus on production readiness guidance, testing coverage, and customization patterns. The repository serves as an excellent starting point for learning agent development and as a reference implementation for various agent patterns and capabilities.

---

*Last Updated: November 16, 2025*
*Created for Development Branch: claude/add-project-documentation-01Tg7MHHqVerMQNkwpeSV231*
