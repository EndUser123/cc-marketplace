# ai-pcli — distilled (11 files, 74 kB → 18 kB, 75.6% compression)

## ai_cli.py

```python
# Core execution
run_parallel_llm(query: str, qwen_only=False, gemini_only=False, codex_only=False,
    opencode_only=False, glm_flash_only=False, pi_m27_only=False, pi_glm_only=False,
    copilot_only=False, timeout=180, output_format="text", verbose=False,
    opencode_models=[], context_file=None) -> dict[str, Any]
route_query_to_clis(query: str) -> list[str]
expand_prompt(query: str) -> str
format_results / format_summary / format_aggregate / format_complete / format_diff / format_quality_weighted(results: dict) -> str

# Routing rules
ROUTING_RULES = {
    "codex":  ["api", "function", "code", "implement", "refactor"],
    "qwen":   ["analyze", "compare", "evaluate"],
    "gemini": ["whole codebase", "entire project", "all files", "large context"],
    "opencode": ["plan", "strategy", "roadmap", "architecture", "creative", "write", "story"],
}
```

## file_context.py

```python
build_context_from_paths(paths: list[str], extensions=None, use_repo_map=False)
    -> tuple[str, dict[str, Any]]  # (context_str, metadata)
collect_files_from_paths(paths, extensions=None, max_files=20) -> list[Path]
format_files_for_llm(files: list[Path], use_repo_map=False) -> str
```

## performance_logger.py

```python
@dataclass CliExecutionRecord:
    timestamp, cli_name, task_type, query_preview, duration_seconds, outcome, output_length
class CliPerformanceLogger:
    log_execution(cli_name, task_type, query, duration_seconds, outcome, output_length, error_message=None)
    get_all_records() / get_records_for_task(task_type) / get_records_for_cli(cli_name)
    get_performance_stats(task_type=None) -> dict
```

## prompt_templates.py

```python
class TaskType(Enum):
    CODE_REVIEW, PLANNING, BRAINSTORM, RESEARCH, DEBUG, REFACTOR, GENERAL

SOLO_DEV_CONSTRAINTS = "solo-dev environment: single developer, simple>enterprise,
    pragmatic>comprehensive, local>CI, avoid over-engineering"

PROMPT_TEMPLATES: dict[TaskType, str]  # per-task prompt with output format specs
build_prompt(query: str, task_type: TaskType, context: str | None = None) -> str
```

## task_classifier.py

```python
class TaskType(Enum): CODE_REVIEW, PLANNING, BRAINSTORM, RESEARCH, DEBUG, REFACTOR, GENERAL
classify_task(query: str) -> ClassificationResult  # (task_type, confidence, matched_keywords, reasoning)
```

## structured_response.py

```python
@dataclass Finding: category, severity, title, description
@dataclass CliResponse: cli_name
@dataclass AggregatedResponse: query, timestamp
extract_findings_from_text/json(output, cli_name, model_id=None) -> list[Finding]
build_structured_response(cli_name, output, error=None, response_time_ms=0, success=True) -> CliResponse
calculate_agreement_level(responses: list[CliResponse]) -> float
format_structured_output(responses, query, context_files, total_time_ms) -> AggregatedResponse
```

## cli_detector.py

```python
CLI_TOOLS = {  # npm-based: qwen, gemini, codex, pi
    "qwen":   {"command": "qwen",    "install": "npm install -g qwen-code"},
    "gemini": {"command": "gemini",   "install": "npm install -g @google/gemini-cli"},
    "codex":  {"command": "codex",   "install": "npm install -g @openai/codex"},
    "pi":     {"command": "pi",      "install": "npm install -g @mariozechner/pi-coding-agent"},
}
ENV_VARS = {"CHUTES_API_KEY", "ZAI_API_KEY"}
check_cli_installation(cli_id) / check_env_vars() / get_all_cli_status() -> dict
```

## scripts/cli.py

```python
cmd_health / cmd_models / cmd_list(args) -> int
build_parser() -> argparse.ArgumentParser
```

## scripts/filter_models.py

```python
BROKEN_MODELS = {"openrouter/openrouter/sherlock-dash-alpha", ...}
CACHE_FILE = ~/.cache/ai-cli/opencode_models.txt (12h TTL)
get_cached_models() / save_to_cache(data) / fetch_models(force_refresh=False) -> str
```

## scripts/analyze_security.py

```python
analyze_file(file_path: str, output_file: str = None) -> str
```
