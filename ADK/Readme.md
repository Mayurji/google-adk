## Getting Started With Google's Agent Development Kit

It is a flexible and modular framework for developing and deploying AI agents.

**Multi-Tool Agent**

![alt text](image.png)

**Set up**

```bash
python3 -m venv google_adk
source google_adk/bin/activate
pip install google-adk
```

**Project Structure**

- Set the .env with GOOGLE_API_KEY and GOOGLE_GENAI_USE_VERTEXAI.

```
parent_folder/
    multi_tool_agent/
        __init__.py
        agent.py
        .env
```

**Agent**

1. Define Weather tool
2. Define Time tool
3. Initialize an Agent from ADK with tools and LLM details.

**Run your Agent**

```
adk run multi_too_agent
```
