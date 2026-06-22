# restaurant-name-generator-groq
# Automated Gastronomic Nomenclature and Menu Synthesizer Using Groq-Accelerated LLM Architectures

## Abstract
This repository contains the source code for an intelligent, LLM-driven computational framework designed to automate the generation of contextual restaurant branding and corresponding culinary menus. By leveraging the **LangChain** orchestration framework and **Groq’s** ultra-low-latency Large Language Model inference engine, the system demonstrates an efficient implementation of decoupled, state-dependent prompt sequencing. The application demonstrates how domain-specific semantic generation can be executed with near-zero deterministic latency, offering an engineering blueprint for real-time generative AI workflows.

---

## System Architecture & Theoretical Framework

The system utilizes a modular, pipelined architecture to transform a single user-defined linguistic variable (Cuisine Type) into a multi-tiered, semantically cohesive brand profile.

mermaid
graph TD
    %% Style Definitions
    classDef input fill:#e1f5fe,stroke:#039be5,stroke-width:2px;
    classDef process fill:#fff3e0,stroke:#ffb74d,stroke-width:2px;
    classDef engine fill:#ede7f6,stroke:#7e57c2,stroke-width:2px;
    classDef output fill:#e8f5e9,stroke:#66bb6a,stroke-width:2px;

    %% Nodes
    A([User Input: Cuisine Type]):::input
    
    subgraph Execution_Pipeline [LangChain Sequential Chain Orchestration]
        B[Prompt Template 1: Branding Agent]:::process
        C[Prompt Template 2: Menu Generation Agent]:::process
    end

    D[Groq LPU Inference Engine<br/>Ultra-Low Latency LLM Execution]:::engine
    E([Structured UI Presentation Layer<br/>Streamlit Frontend]):::output

    %% Data Flow Dependencies
    A --> B
    B -->|1. Submit Payload| D
    D -->|2. Return Restaurant Name| C
    C -->|3. Submit Composite Payload| D
    D -->|4. Return Final Synthesized Menu| E

    %% Layout Adjustment
    style Execution_Pipeline fill:#fafafa,stroke:#ccc,stroke-dasharray: 5 5;

### Core Methodology
1. **Sequential Prompt Chaining:** Instead of a single complex inference call, the task is decomposed into isolated cognitive steps using sequential chains (`SequentialChain`). This isolates semantic errors and ensures that menu item generation is tightly coupled with the generated restaurant moniker.
2. **Asymmetric Resource Utilization:** By employing Groq's LPU (Language Processing Unit) architecture, the system minimizes token-to-token latency, making it viable for high-throughput, real-time consumer applications.
3. **Decoupled Architecture:** The backend analytical logic (`langchain_helper.py`, `llmAgent.py`) is completely decoupled from the user interface layer (`app.py`), adhering to strict software engineering separation of concerns.

---

## File Structure & Component Analysis

* **`app.py`**: The presentation layer implemented via Streamlit. It manages client-side state, renders the user interface, and handles reactive inputs.
* **`langchain_helper.py`**: The core logical abstraction layer. It defines the LLM prompt templates, instantiates the Groq inference pipelines, and constructs the sequential execution chains.
* **`llmAgent.py` / `groqLang1.py`**: Experimental modules exploring independent agentic behavior and direct API interactions with the Groq ecosystem.
* **`requirements.txt`**: Manifest containing strict version dependencies required to guarantee deterministic behavior across different deployment environments.

---

## Installation & Environment Setup

### Prerequisites
* Python 3.9 or higher
* A valid Groq API Key (accessible via the [Groq Console](https://console.groq.com/))

### Deployment Steps

1. **Clone the Repository:**
   bash
   git clone [https://github.com/Shashikala-11/restaurant-name-generator-groq.git](https://github.com/Shashikala-11/restaurant-name-generator-groq.git)
   cd restaurant-name-generator-groq

2.Configure Environment Variables:
Create a .env file in the root directory to store sensitive cryptographic credentials securely:
GROQ_API_KEY=your_secure_groq_api_key_here

3. Install Dependencies:
   pip install -r requirements.txt

4. Execution & Usage
To initialize the local web server and evaluate the execution pipeline, run the following command:
streamlit run app.py

### Evaluation Protocol
Select or input the target Cuisine type via the graphical sidebar.

The system triggers the SequentialChain, passing the cuisine payload to the primary model.

The interface renders the scientifically optimized Restaurant Name alongside an algorithmically curated selection of Menu Items.

### Technical Dependencies
The system relies on the following core frameworks to execute its pipeline:

**LangChain / LangChain-Community:** Facilitates prompt engineering abstractions, memory management, and chain sequencing.

**Groq API Client:** Acts as the high-speed interface to query remote LPUs.

**Streamlit:** Provides the reactive web serving infrastructure.

**Python-Dotenv:** Manages environment-level security boundaries.

### Future Research & Extensions

**Retrieval-Augmented Generation (RAG):** Integrating a vector database (e.g., Pinecone or ChromaDB) loaded with real-world culinary datasets to eliminate hallucinations in regional menu generation.

**Multi-Agent Classifiers:** Implementing a supervisor agent layout to critically evaluate the generated names against trademark databases before final rendering.
