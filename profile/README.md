# Spring AI Alibaba

Build Java agents and stateful workflows with Spring AI and Spring Boot. Start with `ReactAgent` for an agent that calls tools, or use Graph Core directly when your application needs explicit control over state, branching, and checkpoints.

## Run your first agent

The [Chatbot example](https://github.com/spring-ai-alibaba/examples/tree/main/framework-examples/chatbot) runs a `ReactAgent` with an embedded chat UI. It uses published Maven dependencies. With JDK 17 or later, Maven, and a DashScope API key set in `AI_DASHSCOPE_API_KEY`, run:

```sh
git clone https://github.com/spring-ai-alibaba/examples.git
cd examples
mvn -f framework-examples/chatbot/pom.xml spring-boot:run
```

Open `http://localhost:8080/chatui/index.html` to chat. To add an agent to your own application, follow the [quick start](https://java2ai.com/en/docs/quick-start/) and [version guide](https://java2ai.com/en/docs/versions/).

## Find the right repository

| I want to… | Repository | What I’ll find |
| --- | --- | --- |
| Build an agent or coordinate several agents | [agent-framework](https://github.com/spring-ai-alibaba/agent-framework) | `ReactAgent`, tools, context management, and sequential or parallel agents. Agent Framework runs on Graph Core. |
| Define a workflow node by node | [graph-core](https://github.com/spring-ai-alibaba/graph-core) | `StateGraph`, conditional edges, streaming, and checkpoints for pausing and resuming execution. |
| Give users a browser interface to chat with an agent | [studio-chat-ui](https://github.com/spring-ai-alibaba/studio-chat-ui) | The embedded Spring Boot chat UI and its standalone frontend. The embedded Maven artifact is `spring-ai-alibaba-studio`. |
| Trace runs and evaluate agent responses | [spring-ai-alibaba-admin](https://github.com/spring-ai-alibaba/spring-ai-alibaba-admin) | The Admin console and backend for tracing, prompt management, datasets, and evaluation experiments. |
| Connect a model or integrate a vector store | [spring-ai-extensions](https://github.com/spring-ai-alibaba/spring-ai-extensions) | Spring AI integrations, including DashScope models, document readers, vector stores, and MCP support. |
| Learn from a working application | [examples](https://github.com/spring-ai-alibaba/examples) | Start in [framework-examples/](https://github.com/spring-ai-alibaba/examples/tree/main/framework-examples) for agents, handoffs, RAG, and workflows. The other top-level directories contain the broader Spring AI Alibaba example collection. |

## Releases and the main repository

[alibaba/spring-ai-alibaba](https://github.com/alibaba/spring-ai-alibaba) hosts the Spring AI Alibaba BOM, Spring Boot starters, and [release notes](https://github.com/alibaba/spring-ai-alibaba/releases). Its source tree also retains the original framework, UI, Admin, and example directories. For component source, build instructions, or a component-specific contribution, use the corresponding repository above.

## Applications built with Spring AI Alibaba

- [Lynxe (formerly JManus)](https://github.com/spring-ai-alibaba/Lynxe) provides a visual workspace for building agents with prompts.
- [DataAgent](https://github.com/spring-ai-alibaba/DataAgent) lets users query data in natural language.
- [DeepResearch](https://github.com/spring-ai-alibaba/deepresearch) demonstrates a research agent built on graph orchestration.
