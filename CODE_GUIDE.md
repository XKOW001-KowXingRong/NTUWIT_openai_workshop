# Code guide: Halcyon Air Data Agent

## What this agent does

This programme answers questions about fictional airline tables. It can look up rows, calculate new values, and label passenger comments. It shows the steps it took so a reader can inspect how it reached an answer.

## Every file in the repo

| File | Layer | What it does | Built in stage |
|---|---|---|---|
| `README.md` | Project overview | Introduces the project, setup, and endpoints. | Starter |
| `HANDBOOK.md` | Workshop guide | Explains the lab and gives the prompts for all six stages. | Starter |
| `AGENTS.md` | Codex instructions | Sets the workshop rules for code changes. | Starter |
| `SETUP.md` | Setup notes | Holds additional project setup instructions. | Starter |
| `pyproject.toml` | Project configuration | Lists Python requirements and pytest settings. | Starter |
| `uv.lock` | Dependency lock | Records resolved package versions for repeatable installs. | Starter |
| `.env.example` | Configuration template | Shows the environment settings to copy when creating a private `.env`. | Starter |
| `.gitignore` | Git safety | Keeps secrets, virtual environments, and caches out of Git. | Starter |
| `.gitattributes` | Git configuration | Sets file handling rules for Git. | Starter |
| `.codex/hooks.json` | Codex configuration | Connects the workshop guard script to Codex events. | Starter |
| `.codex/hooks/guard.py` | Codex safety hook | Blocks commands that would expose secrets or modify tests. | Starter |
| `.agents/skills/explain-code/SKILL.md` | Codex skill | Gives the instructions for writing this guide. | Starter |
| `.agents/skills/preflight-check/SKILL.md` | Codex skill | Describes the repository safety check before publishing. | Starter |
| `.agents/skills/tutor/SKILL.md` | Codex skill | Explains how to answer beginner questions about the code. | Starter |
| `.agents/skills/workshop-stage/SKILL.md` | Codex skill | Describes how to build one workshop stage at a time. | Starter |
| `.agents/skills/workshop-stage/references/stage-1.md` | Stage specification | Specifies the catalogue and row-reading tools. | Stage 1 |
| `.agents/skills/workshop-stage/references/stage-2.md` | Stage specification | Specifies the ReAct tool loop. | Stage 2 |
| `.agents/skills/workshop-stage/references/stage-3.md` | Stage specification | Specifies planning and feature engineering. | Stage 3 |
| `.agents/skills/workshop-stage/references/stage-4.md` | Stage specification | Specifies sentiment prediction. | Stage 4 |
| `.agents/skills/workshop-stage/references/stage-5.md` | Stage specification | Specifies the judge and one revision attempt. | Stage 5 |
| `.agents/skills/workshop-stage/references/stage-6.md` | Stage specification | Specifies the code guide. | Stage 6 |
| `app/__init__.py` | Python package | Marks `app` as an importable Python package. | Starter |
| `app/main.py` | API | Serves the chat page and handles health and chat requests. | Starter |
| `app/graph.py` | Orchestration | Runs the plan, act, judge, and answer nodes. | Stages 2, 3, 5 |
| `app/llm.py` | Model access | Contains the calls to the language model. | Starter |
| `app/tools.py` | Tools | Defines table tools, computation, sentiment summary, and tool schemas. | Stages 1, 3, 4 |
| `app/predict.py` | Prediction | Labels feedback comments using Hugging Face or an offline fallback. | Stage 4 |
| `app/schemas.py` | Data contracts | Defines the Pydantic models passed between the application parts. | Starter |
| `app/static/index.html` | Interface | Displays the chat, plan, tool calls, judge result, and trace. | Starter |
| `data/routes.csv` | Data | Contains one row per route. | Starter data |
| `data/flights.csv` | Data | Contains flight dates, routes, capacity, fares, fuel, and delays. | Starter data |
| `data/feedback.csv` | Data | Contains passenger comments linked to routes and flights. | Starter data |
| `tests/test_stages.py` | Tests | Checks the expected behaviour of each workshop stage. | Starter; do not edit |
| `submission-qr.png` | Workshop asset | Shows the QR code for the submission form. | Starter |
| `CODE_GUIDE.md` | Documentation | Explains the files and the main code workflows. | Stage 6 |

## The journey of one question

Here is how “What is the average load factor for each route?” travels through the programme:

1. **The browser** — `app/static/index.html`, in `ask`, sends the typed message to `/api/chat` as JSON.
2. **The API** — `app/main.py`, in `chat`, validates the message with `ChatRequest` and awaits `run_graph`.
3. **The graph state** — `app/graph.py`, in `run_graph`, creates an `AgentState` and starts at the `plan` node.
4. **The plan** — `plan_node` calls `llm.parse` with the `Plan` model. It stores the plan and adds the question and plan to the conversation.
5. **The model turn** — `act_node` calls `llm.respond` with available tool schemas. The model can ask to run `compute`.
6. **The tool** — `run_tool` validates the JSON arguments as `ComputeArgs`, then calls `compute`. `compute` reads flight rows, calculates passengers divided by seats for each row, then takes the mean for each route.
7. **The observation** — `act_node` puts the tool result back into the conversation. The model reads it and writes a draft answer.
8. **The review** — `judge_node` asks the model for a `Verdict` about whether the draft is supported by tool results. An ungrounded answer can return to `act` once.
9. **The response** — `answer_node` copies the draft into `state.final_answer`. `chat` packages the answer, plan, tool calls, verdict, and trace in a `ChatResponse`.
10. **The display** — the browser shows the answer. `renderTrace` displays the plan, tool calls, judge badge, and graph path under “How I got this answer”.

## Key workflows with code

### Tools and their schemas

`app/tools.py` — `TOOLS`:

```python
TOOLS: dict[str, Tool] = {
    t.name: t
    for t in [
        Tool(name="list_tables", description="List every table in the Halcyon Air catalogue.", args_model=ListTablesArgs, fn=list_tables),
        Tool(name="describe_table", description="Get column names, types and example values for one table.", args_model=DescribeTableArgs, fn=describe_table),
        Tool(name="read_rows", description="Read rows from a table, with optional filters.", args_model=ReadRowsArgs, fn=read_rows),
        Tool(name="compute", description="Do arithmetic feature engineering on rows in memory, then aggregate (mean, sum, min, max, count), optionally grouped.", args_model=ComputeArgs, fn=compute),
        Tool(name="predict_sentiment", description="Predict POSITIVE or NEGATIVE sentiment for passenger feedback comments with a Hugging Face model, and count the labels.", args_model=PredictSentimentArgs, fn=predict_sentiment),
    ]
}
```

Each entry connects a public tool name to a Pydantic argument model and a Python function. This registry is how `run_tool` knows what function to call after checking the arguments.

`app/tools.py` — `tool_schemas`:

```python
def tool_schemas() -> list[dict]:
    """The tool list in the format the OpenAI Responses API expects."""
    return [
        {
            "type": "function",
            "name": t.name,
            "description": t.description,
            "parameters": _inline_refs(t.args_model.model_json_schema()),
        }
        for t in TOOLS.values()
    ]
```

The tool definitions become JSON descriptions that the model can inspect. `run_tool` finds a registered tool, parses the supplied JSON, validates it with that tool’s Pydantic model, and calls the function; invalid names or arguments become error dictionaries.

`app/tools.py` - `run_tool`:

```python
def run_tool(name: str, raw_arguments: str) -> dict:
    """Validate the LLM's arguments with Pydantic, run the tool, and never crash the agent."""
    if name not in TOOLS:
        return {"error": f"Unknown tool '{name}'"}
    tool = TOOLS[name]
    try:
        args = tool.args_model.model_validate(json.loads(raw_arguments or "{}"))
        return tool.fn(args)
    except NotImplementedError:
        return {"error": f"Tool '{name}' has not been built yet. Finish its workshop stage."}
    except (ValidationError, ValueError, KeyError, json.JSONDecodeError) as exc:
        return {"error": f"{type(exc).__name__}: {exc}"}
```

An unknown tool name is handled before looking up its function. Pydantic checks that JSON arguments match the registered model, and expected errors are returned in a form the agent can read.

### The ReAct loop

`app/graph.py` — `act_node`:

```python
async def act_node(state: AgentState) -> str:
    """ReAct: the model Reasons, picks a tool (Act), we run it, it reads the result (Observe). Repeat."""
    for round_number in range(1, MAX_TOOL_ROUNDS + 1):
        response = await llm.respond(AGENT_INSTRUCTIONS, state.messages, tool_schemas())
        state.messages.extend(response.output)
        calls = [item for item in response.output if item.type == "function_call"]

        if not calls:
            state.draft_answer = response.output_text
            state.log("act", f"answered after {round_number - 1} tool round(s)")
            return "judge"

        for call in calls:
            result = await asyncio.to_thread(run_tool, call.name, call.arguments)
            result_text = json.dumps(result, default=str)
```

ReAct means the model reasons about what it needs, acts by requesting a tool, then observes the returned result. The bounded loop keeps asking for a model turn until it gets a plain answer or reaches `MAX_TOOL_ROUNDS`.

### Planning with structured output

`app/graph.py` — `plan_node`:

```python
async def plan_node(state: AgentState) -> str:
    """Chain-of-thought made visible: write a structured plan before acting."""
    state.plan = await llm.parse(PLANNER_INSTRUCTIONS, state.question, Plan)
    state.log("plan", "; ".join(f"{step.step}. {step.tool}: {step.purpose}" for step in state.plan.steps))
    state.messages = [{
        "role": "user",
        "content": f"Question: {state.question}\n\nPlan:\n{state.plan.model_dump_json(indent=2)}",
    }]
    return "act"
```

`llm.parse` asks the model for a response matching a Pydantic class. The `Plan` model contains a goal and a list of `PlanStep` values; each step has a number, a tool name, and a purpose, so the plan can be checked and displayed as data.

`app/llm.py` - `parse`:

```python
async def parse(instructions: str, user_text: str, schema: type[T]) -> T:
    """Ask for a reply that must match a Pydantic class (structured output)."""
    response = await get_client().responses.parse(
        instructions=instructions,
        input=[{"role": "user", "content": user_text}],
        text_format=schema,
        **_common_params(),
    )
    return response.output_parsed
```

`app/schemas.py` - `Plan`:

```python
class PlanStep(BaseModel):
    step: int
    tool: ToolName
    purpose: str


class Plan(BaseModel):
    """The plan the agent writes before it touches any data."""

    goal: str
    steps: list[PlanStep]
```

The `schema` argument tells `parse` the required response shape. Here that shape is `Plan`, whose `steps` field holds a list of `PlanStep` objects.

### Feature engineering

`app/tools.py` — `compute`:

```python
def compute(args: ComputeArgs) -> dict:
    """Filter rows, add derived columns with arithmetic, then aggregate.

    Example: load factor per route
      derive    load_factor = passengers divide seats
      group_by  route
      aggregate mean of load_factor
    """
    rows = [dict(row) for row in apply_filters(load_table(args.table), args.filters)]
    for derive in args.derive:
        for row in rows:
            left = _operand(row, derive.left)
            right = _operand(row, derive.right)
            if derive.op == "add":
                row[derive.name] = left + right
            elif derive.op == "subtract":
                row[derive.name] = left - right
            elif derive.op == "multiply":
                row[derive.name] = left * right
            elif derive.op == "divide":
                row[derive.name] = left / right if right != 0 else 0.0
```

`compute` copies rows before adding derived values, which avoids changing the cached source table. It then aggregates the requested column, optionally grouping rows by a second column.

### The predictive model

`app/tools.py` — `predict_sentiment`:

```python
def predict_sentiment(args: PredictSentimentArgs) -> dict:
    """Run the sentiment model over feedback comments and summarise the labels."""
    rows = apply_filters(load_table("feedback"), args.filters)[: args.limit]
    predictions, source = classify_comments([row["comment"] for row in rows])
    per_row = []
    counts: dict[str, int] = {}
    for row, prediction in zip(rows, predictions):
        label = prediction["label"]
        per_row.append({
            "feedback_id": row["feedback_id"],
            "route": row["route"],
            "label": label,
            "score": prediction["score"],
        })
        counts[label] = counts.get(label, 0) + 1
```

The tool sends the selected comments to `classify_comments`, counts the returned labels, and keeps the model source in its result. In `app/predict.py`, `classify_comments` tries Hugging Face when `HF_TOKEN` is set and returns keyword-based fallback predictions if no token is set or the call fails.

`app/predict.py` - `classify_comments`:

```python
def classify_comments(comments: list[str]) -> tuple[list[dict], str]:
    """Return one {label, score} per comment, plus which model produced them."""
    token = os.getenv("HF_TOKEN", "").strip()
    if token:
        try:
            from huggingface_hub import InferenceClient

            client = InferenceClient(token=token, timeout=20)
            results = []
            for text in comments:
                top = client.text_classification(text, model=HF_MODEL)[0]
                results.append({"label": top.label.upper(), "score": round(float(top.score), 3)})
            return results, f"huggingface:{HF_MODEL}"
        except Exception as exc:
            print(f"[predict] Hugging Face call failed, using fallback: {exc}")
    return [_fallback(comment) for comment in comments], "fallback"
```

The function reads the token when called, not when Python imports the module. If the hosted call is unavailable, it catches the error and returns fallback labels from the word lists.

**Configuration note:** `.env.example` documents `OPENROUTER_API_KEY` and `OPENROUTER_MODEL`, while `app/llm.py` currently reads `OPENAI_API_KEY` and `OPENAI_MODEL`. This guide describes the code as written; check the workshop setup instructions if live model calls do not start.

### LLM-as-a-judge

`app/graph.py` — `judge_node`:

```python
async def judge_node(state: AgentState) -> str:
    """LLM-as-a-judge: a second model call checks the draft against the evidence."""
    evidence = "\n".join(
        f"- {call.tool}({call.arguments}) -> {call.result_preview}"
        for call in state.tool_calls
    ) or "- (no tools called)"
    prompt = (
        f"Question: {state.question}\n\nTool results:\n{evidence}"
        f"\n\nDraft answer:\n{state.draft_answer}"
    )
    state.verdict = await llm.parse(JUDGE_INSTRUCTIONS, prompt, Verdict)
    state.log(
        "judge",
        f"grounded={state.verdict.grounded} score={state.verdict.score}: {state.verdict.feedback}",
    )
```

The judge compares the draft with evidence saved from tool calls and returns a structured `Verdict`. That model records whether the answer is grounded, a score from 1 to 5, and feedback; the graph can send a rejected answer back for one revision.

`app/schemas.py` - `Verdict`:

```python
class Verdict(BaseModel):
    """LLM-as-a-judge result: is the draft answer supported by the tool results?"""

    grounded: bool
    score: int = Field(ge=1, le=5)
    feedback: str
```

### Graph orchestration and state

`app/graph.py` — `NODES` and `run_graph`:

```python
NODES: dict[str, Callable[[AgentState], Awaitable[str]]] = {
    "plan": plan_node,
    "act": act_node,
    "judge": judge_node,
    "answer": answer_node,
}


async def run_graph(question: str, start: str = "plan") -> AgentState:
    state = AgentState(question=question)
    node, steps = start, 0
    while node != "END":
        steps += 1
        if steps > MAX_GRAPH_STEPS:
            state.final_answer = state.draft_answer or "Stopped: the graph took too many steps."
            state.log("graph", "stopped: step limit reached")
            break
        node = await NODES[node](state)
    return state
```

The `NODES` dictionary maps simple names to functions, and each function returns the next name to run. A single `AgentState` carries the question, messages, plan, tool calls, draft, verdict, trace, and final answer through the graph.

`app/schemas.py` - `AgentState`:

```python
class AgentState(BaseModel):
    """Everything the agent knows during one question.

    Each node in graph.py reads this object, updates a few fields, and
    returns the name of the next node. Nothing is hidden in global variables.
    """

    question: str
    plan: Plan | None = None
    messages: list[Any] = Field(default_factory=list)  # conversation sent to the LLM
    tool_calls: list[ToolCallRecord] = Field(default_factory=list)
    draft_answer: str | None = None
    verdict: Verdict | None = None
    revisions: int = 0
    trace: list[TraceStep] = Field(default_factory=list)
    final_answer: str | None = None
```

Default factories give each question its own lists, while optional fields stay empty until their node fills them. The state is the shared notebook for one run through the graph.

### Async Python

`app/graph.py` — `act_node`:

```python
async def act_node(state: AgentState) -> str:
    for round_number in range(1, MAX_TOOL_ROUNDS + 1):
        response = await llm.respond(AGENT_INSTRUCTIONS, state.messages, tool_schemas())
        calls = [item for item in response.output if item.type == "function_call"]
        for call in calls:
            result = await asyncio.to_thread(run_tool, call.name, call.arguments)
```

`async def` marks a function that can pause while waiting. `await` lets the rest of the application keep working during model requests, and `asyncio.to_thread` runs synchronous table and prediction work without blocking the event loop.

### Safety

`.gitignore`:

```gitignore
# Secrets: never commit these
.env
.env.*
!.env.example

# Python and uv
.venv/
__pycache__/
*.pyc
.pytest_cache/
```

`.codex/hooks/guard.py` — command rules:

```python
SHELL_RULES = [
    (r"\.env(?!\.example)\b", "Blocked: .env holds secret keys. Reading it would copy them into the model's context. Use .env.example instead."),
    (r"\bgit\s+(commit|push)\b", "Blocked: the student commits and pushes themselves (see HANDBOOK.md section 5)."),
    (r"\b(pip|uv)\s+(install|add)\b", "Blocked: this workshop uses only the dependencies in pyproject.toml."),
]
```

The ignore rules keep private settings and generated Python files out of Git. The Codex hook blocks commands that read `.env`, install packages, or commit and push; the code also limits tool rounds, judge revisions, and total graph steps so loops stop.

`app/graph.py` - workflow limits:

```python
MAX_TOOL_ROUNDS = 6   # ReAct loop limit inside the act node
MAX_REVISIONS = 1     # how many times the judge may send the agent back
MAX_GRAPH_STEPS = 8   # safety net for the whole graph
```

These limits put an end to repeated tool calls and retries, even if the model never reaches a useful answer.

## Glossary

- **Agent:** A model guided by a programme that can use tools and take several steps.
- **API:** A defined way for one programme to send a request to another.
- **Async:** A way to wait for slow work without freezing the rest of the server.
- **CSV:** A text file that stores rows and columns separated by commas.
- **Data model:** A class describing which fields a piece of data should have.
- **Feature engineering:** Making useful new values from existing data, such as passengers divided by seats.
- **Fallback:** A simpler method used when the preferred service is unavailable.
- **Graph node:** One named step in the agent’s workflow.
- **LLM:** A large language model that generates text from instructions and input.
- **Pydantic:** A Python library that checks data against declared models.
- **ReAct:** A loop where the model reasons, acts with tools, and observes results.
- **Schema:** A description of the fields and types expected in data.
- **State:** The information carried between graph nodes while answering one question.
- **Tool:** A Python function the model can request the programme to run.
- **Trace:** A record of which workflow steps ran and what they did.

## Three things to try next

1. Add a new question suggestion card in `app/static/index.html` and make sure it is sent through the existing `ask` function.
2. Add a useful derived metric to a `compute` request, such as revenue per passenger, and compare its grouped result by route.
3. Add a short glossary term here for a Python or agent concept you want to remember, using an example from this code.
