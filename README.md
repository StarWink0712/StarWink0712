# Hi, I'm OgawaAya 👋

I'm a backend engineer on the TikTok Ads team. I work with Java and Go and contribute to AI agent runtimes and workflow orchestration in Python.

## Open source contributions

**[ByteDance · DeerFlow](https://github.com/bytedance/deer-flow)** [![DeerFlow stars](https://img.shields.io/github/stars/bytedance/deer-flow?style=flat-square&label=stars)](https://github.com/bytedance/deer-flow/stargazers) · [**Merged PR #9490**](https://github.com/bytedance/deer-flow/pull/9490)

I fixed a bug that could stop long-running agents early. DeerFlow now calculates the LangGraph step budget from the active middleware chain and enforces the turn limit across goal continuations.

**[Apache Airflow](https://github.com/apache/airflow)** [![Airflow stars](https://img.shields.io/github/stars/apache/airflow?style=flat-square&label=stars)](https://github.com/apache/airflow/stargazers) · [**Open PR #79023**](https://github.com/apache/airflow/pull/79023)

I reproduced a race condition that could rerun an async deadline callback when Airflow couldn't serialize its result. My patch reports the failure in the same sync cycle as trigger completion and adds regression tests.

**[LangChain · Deep Agents](https://github.com/langchain-ai/deepagents)** · [Design discussion #7588](https://github.com/langchain-ai/deepagents/issues/7588#issuecomment-8181526925)

I proposed running QuickJS in a separate process while keeping tool execution in the parent process.

## Featured project

### [TIDE-Agent-Tutorial](https://github.com/StarWink0712/TIDE-Agent-Tutorial)

An eight-chapter tutorial in Chinese that follows a futures research agent as it builds a dashboard, compares contracts, and remembers user preferences. Explore tool calls, memory, and task recovery through annotated source code and offline exercises that run without an API key.

### Languages & Tools

<p>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" width="42" height="42" alt="Java" />&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/go/go-original.svg" width="42" height="42" alt="Go" />&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/swift/swift-original.svg" width="42" height="42" alt="Swift" />&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" width="42" height="42" alt="TypeScript" />&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" width="42" height="42" alt="Python" />&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original.svg" width="42" height="42" alt="React" />&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original.svg" width="42" height="42" alt="Docker" />&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" width="42" height="42" alt="Git" />
</p>

### Background

I studied at the University of Electronic Science and Technology of China (UESTC). My research focuses on image processing.

<details>
<summary>GitHub activity</summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/StarWink0712/StarWink0712/main/assets/stats-dark.svg" />
    <img src="https://raw.githubusercontent.com/StarWink0712/StarWink0712/main/assets/stats-light.svg" width="49%" alt="GitHub statistics" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/StarWink0712/StarWink0712/main/assets/languages-dark.svg" />
    <img src="https://raw.githubusercontent.com/StarWink0712/StarWink0712/main/assets/languages-light.svg" width="49%" alt="Languages in public repositories" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/StarWink0712/StarWink0712/main/assets/github-contribution-grid-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/StarWink0712/StarWink0712/main/assets/github-contribution-grid-snake.svg" width="100%" alt="GitHub contribution graph" />
  </picture>
</p>

</details>
