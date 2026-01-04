# ReAct Agent

A Python implementation of the **ReAct (Reasoning + Acting)** framework for building AI agents that can reason through problems and execute actions using available tools.

## What is ReAct?

ReAct is an agent architecture that combines **reasoning** (thinking through problems step-by-step) with **acting** (executing tools/actions). The agent iteratively:
1. **Thinks** about what to do next
2. **Acts** by calling a tool
3. **Observes** the result
4. Repeats until it can provide a final answer

This creates a reasoning loop where the agent can break down complex tasks, use tools dynamically, and adapt based on observations.

## Architecture Overview

```
User Input
 ↓
Agent builds context
   ├─ System/agent instructions (prompt_template.py)
   ├─ Relevant thread history (conversation messages)
   ├─ Available tool schemas (dynamically loaded from tools list)
   └─ Environment info (OS, file list, working directory)
 ↓
Agent calls the Model via OpenAI API (OpenRouter)
 ↓
Model reasons over the provided context
   ├─ Understands the user request
   ├─ Understands available tools via schemas
   └─ Decides whether to answer or call tools
 ↓
Model outputs a decision (Thought + Action OR Final Answer)
 ↓
Agent interprets the model's decision
   ├─ Extracts <thought> (reasoning)
   ├─ Extracts <action> (tool call) OR <final_answer>
   └─ Parses action into function name + arguments
 ↓
Agent executes one or more actions:
   ├─ Answer directly (no external data needed)
   ├─ Tool call (execute code/APIs as requested by model)
   └─ Multiple steps (chained tool calls)
 ↓
Agent updates context with new results
   └─ Tool outputs wrapped in <observation> tags
 ↓
Agent calls the Model again (loop continues)
 ↓
Model generates the final response
 ↓
User receives <final_answer>
```

## Core Components

### 1. `agent.py` - ReActAgent Class

The main orchestrator that implements the ReAct loop:

- **`__init__`**: Initializes tools, model, and OpenAI client
- **`run(user_input)`**: Main loop that:
  - Builds initial message context with system prompt + user question
  - Calls model repeatedly until `<final_answer>` is detected
  - Extracts `<thought>`, `<action>`, and `<observation>` from responses
  - Executes tool calls and appends observations to message history
- **`parse_action(code_str)`**: Parses model's action string (e.g., `read_file("/path/to/file")`) into function name and arguments
- **`render_system_prompt()`**: Injects available tools, OS info, and file list into the prompt template

### 2. `prompt_template.py` - Communication Protocol

Defines **how the agent communicates** with the LLM using structured XML tags:

```xml
<question>User's question</question>
<thought>Agent's reasoning about what to do</thought>
<action>tool_name(arg1, arg2)</action>
<observation>Result from tool execution</observation>
<final_answer>Agent's final response</final_answer>
```

**Why XML tags?**
- Provides clear structure for parsing model outputs
- Separates reasoning (`<thought>`) from actions (`<action>`)
- Makes it easy to extract specific parts (regex matching)
- Prevents the model from hallucinating observations (it must wait for real tool results)

**The prompt template includes:**
- Instructions on the ReAct loop process
- Examples demonstrating single-step and multi-step reasoning
- Strict rules (e.g., "never generate `<observation>` yourself")
- Dynamic variables: `${tool_list}`, `${operating_system}`, `${file_list}`

### 3. Tools

Built-in tools the agent can use:

- **`read_file(file_path)`**: Read file contents
- **`write_to_file(file_path, content)`**: Write content to a file
- **`run_terminal_command(command)`**: Execute shell commands (requires user confirmation)

Tools are registered in the `ReActAgent` constructor and automatically documented in the system prompt via function signatures and docstrings.

## How It Works: Step-by-Step

1. **User provides a task** (e.g., "Read config.json and summarize it")

2. **Agent builds initial context:**
   ```python
   messages = [
       {"role": "system", "content": system_prompt_with_tools},
       {"role": "user", "content": "<question>Read config.json and summarize it</question>"}
   ]
   ```

3. **Model responds with reasoning + action:**
   ```xml
   <thought>I need to read the config.json file first to see its contents</thought>
   <action>read_file("/path/to/config.json")</action>
   ```

4. **Agent executes the tool:**
   ```python
   observation = read_file("/path/to/config.json")
   # Returns: '{"name": "MyApp", "version": "1.0"}'
   ```

5. **Agent appends observation to context:**
   ```python
   messages.append({
       "role": "user", 
       "content": '<observation>{"name": "MyApp", "version": "1.0"}</observation>'
   })
   ```

6. **Model responds with final answer:**
   ```xml
   <thought>I now have the config contents. I can summarize it.</thought>
   <final_answer>The config.json contains an app named "MyApp" with version 1.0.</final_answer>
   ```

7. **Agent detects `<final_answer>` and returns it to the user**

## Usage

```bash
# Install dependencies
uv sync

# Run the agent
python agent.py /path/to/project/directory
```

The agent will:
1. Prompt you for a task
2. Show its reasoning (`💭 Thought`)
3. Show actions it takes (`🔧 Action`)
4. Show observations (`🔍 Observation`)
5. Return the final answer (`✅ Final Answer`)

## Configuration

Set your OpenRouter API key in `.env`:
```
OPENROUTER_API_KEY=your_key_here
```

The agent uses `openai/gpt-4o` by default (configurable in `main()` function).

## Key Design Decisions

1. **XML Tags for Structure**: Easy to parse with regex, clear separation of concerns
2. **Tool Confirmation**: Terminal commands require user approval for safety
3. **Dynamic Prompt Rendering**: Tools and environment info are injected at runtime
4. **Message History**: Full conversation context is maintained for multi-step reasoning
5. **Error Handling**: Tool execution errors are returned as observations, allowing the agent to adapt

## Extending the Agent

To add new tools:

1. Define a function with a clear docstring:
   ```python
   def search_web(query):
       """Search the web for information about a topic"""
       # Implementation
       return results
   ```

2. Add it to the tools list:
   ```python
   tools = [read_file, write_to_file, run_terminal_command, search_web]
   ```

The agent will automatically include it in the system prompt with its signature and description.

## Example Interaction

```
请输入任务：Create a Python file that prints "Hello World"

💭 Thought: I need to create a new Python file with print statement

🔧 Action: write_to_file(/path/to/hello.py, print("Hello World"))

🔍 Observation: 写入成功

💭 Thought: File created successfully. Task is complete.

✅ Final Answer: I've created a Python file at /path/to/hello.py that prints "Hello World".
```

## References

- [ReAct Paper](https://arxiv.org/abs/2210.03629) - Original research on Reasoning + Acting
- [OpenRouter](https://openrouter.ai/) - LLM API gateway used for model access
