# CLI-Based LLM Agent

A powerful, iterative LLM agent built in **Go** utilizing the **OpenAI SDK**. <br> 
This agent reasons, plans, and executes tools to solve complex tasks directly from your command line.

---

## Features

- **Iterative Reasoning Loop**: Implements a ReAct-style loop where the agent thinks, acts, and observes results.
- **OpenAI Tool Calling**: Seamless integration with OpenAI's function-calling API.
- **Dynamic Tool Dispatch**: Automatically routes tasks to the appropriate internal tool.
- **Capabilities**:
    - **File Read/Write**: Create, read, and modify local files.
    - **Shell Execution**: Execute terminal commands to interact with your environment.

---

## Requirements

- **Go**: Version 1.21 or higher.
- **API Key**: A valid OpenAI API Key.

---

## Setup & Installation

### 1. Clone & Initialize
Clone the repository and install the necessary dependencies:
```bash
git clone <your-repo-url>
cd <your-repo-name>
go mod tidy
```

### 2. Configure your OpenAI API key as an environment var: 
```
export OPENAI_API_KEY=your_key_here
```

### 3. Start doing:

```bash 
go run main.go -p "Refactor the code in provider.py"
```
--- 
### OR build the executable for a permanent setup:
```bash 
go build -o agent
./agent -p "List all hidden files in the current directory"
```
