# LocalScript

[Read in Russian](README_RU.md)

![LocalScript at MTS True Tech Hack 2026](assets/project-banner-en.svg)

Our team built a local Lua coding agent for MWS Octapi at [MTS True Tech Hack 2026](https://truetecharena.ru/contests/true-tech-hack2026#overview). I built the FastAPI service. It accepts a request in English or Russian, generates or edits Lua, checks the output and gives the model another attempt if a check fails.

## From request to script

1. `POST /analyze` determines whether to generate a new script or modify an existing one. It identifies the output format and flags missing details.
2. `POST /generate` retrieves relevant examples from a local collection and sends the task to Ollama.
3. The validator checks the output format, Octapi rules and Lua syntax with `luac`. If a check fails, the model receives the error and tries to fix the output.
4. `POST /validate` also accepts an existing result for a separate check.

For example, the code in [my profile](https://github.com/ahiokk) is missing the `end` that closes an `if` block. The animation shows one repair. A successful syntax check alone cannot tell us whether the script solved the task.

## Run locally

Use Docker Desktop or Docker Engine with Compose. To approximate the hackathon environment, run Ollama with GPU support.

```bash
docker compose up --build
```

Compose starts `ollama`. The `ollama-init` container downloads `qwen2.5-coder:7b` before the application starts. Add `-d` to run the stack in the background.

The initial model download needs a network connection. Inference, example retrieval and syntax checks run locally. The agent does not send prompts or code to an external AI API.

## Try the API

Use a shell that supports the quoting in these examples.

```bash
curl http://localhost:8080/health
```

Analyze a request with an array of email addresses in the workflow context.

```bash
curl -X POST http://localhost:8080/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Return the last email address in the list.",
    "context": {
      "wf": {
        "vars": {
          "emails": ["user1@example.com", "user2@example.com", "user3@example.com"]
        }
      }
    }
  }'
```

Generate a plain Lua script for the same request.

```bash
curl -X POST http://localhost:8080/generate \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Return the last email address in the list.",
    "context": {
      "wf": {
        "vars": {
          "emails": ["user1@example.com", "user2@example.com", "user3@example.com"]
        }
      }
    },
    "target_output_format": "raw_lua"
  }'
```

Modify an existing JSON object with embedded Lua.

```bash
curl -X POST http://localhost:8080/generate \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Update the code to add a squared field.",
    "existing_code": "{\"num\":\"lua{return tonumber('\''5'\'')}lua\"}",
    "target_output_format": "json_with_lua_fields"
  }'
```

Submit a candidate output for validation.

```bash
curl -X POST http://localhost:8080/validate \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Keep only array elements with a value in the Discount or Markdown field.",
    "output": "local result = _utils.array.new() return result",
    "expected_output_format": "raw_lua"
  }'
```

## Regression tests

Run the public cases first.

```bash
docker compose exec app python scripts/run_public_regression.py
```

Run the second set of synthetic cases with a longer request timeout.

```bash
docker compose exec app python scripts/run_public_regression.py --cases eval/synthetic_cases_v2.json --request-timeout-seconds 420
```

## Model configuration

The defaults are in [docker-compose.yml](docker-compose.yml) and [app/llm.py](app/llm.py).

| Setting | Default |
| --- | --- |
| `LOCALSCRIPT_MODEL` | `qwen2.5-coder:7b` |
| `num_ctx` | 4096 |
| `num_predict` | 256 |
| `temperature` | 0 |
| `seed` | 42 |
| `OLLAMA_NUM_PARALLEL` | 1 |

## Code map

| Path | Responsibility |
| --- | --- |
| [app/main.py](app/main.py) | FastAPI routes and request schemas |
| [app/llm.py](app/llm.py) | Task analysis, clarifying questions, generation and retries |
| [app/retrieval.py](app/retrieval.py) | Local example selection |
| [app/validator.py](app/validator.py) | Format checks, platform rules and Lua 5.4 syntax |
| [data/few_shot_examples.json](data/few_shot_examples.json) | Example collection |
| [data/localscript-openapi.yaml](data/localscript-openapi.yaml) | API contract supplied by the organizers |
| [scripts/run_public_regression.py](scripts/run_public_regression.py) | Regression runner for the cases in [eval](eval) |

## Further work

I would expand the example set, check behavior on more offline cases and measure latency and memory use on the target hardware. A short demo and a C4 diagram would also make it easier to follow a request across the services.
