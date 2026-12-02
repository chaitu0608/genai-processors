# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.26.3, Python 3.12 (uv), npm 11.9.0 |
| Overall | **529 tests passed; 1 real bug found and fixed** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| install | PASS | 1s | `uv pip install -q -e '.[dev]' greenlet 'setuptools<81'` |
| test | FAIL | 157s | `python -m pytest -q genai_processors --ignore=genai_processors/contrib -p no:cacheprovider 2>&1 \| tail -15` |

## What this means

The core test suite ran 538 tests: 529 passed. All 9 failures were in the MCP tool tests and come from one real compatibility bug: `pyproject.toml` allows `mcp>=1.26.0`, so a fresh install gets `mcp` 2.x, which renamed `CallToolResult.isError` to `is_error`. With `mcp` below 2.0 all 11 MCP tests pass. This copy now pins `mcp>=1.26.0,<2` (see the "Pin mcp below 2.0" commit).

## Output

<details><summary>install — PASS</summary>

```text
(no output)
```

</details>

<details><summary>test — FAIL</summary>

```text
Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED genai_processors/tests/mcp_test.py::McpToolsTest::test_create_mcp_tool_argument_mapping_explicit
FAILED genai_processors/tests/mcp_test.py::McpToolsTest::test_create_mcp_tool_calls_session
FAILED genai_processors/tests/mcp_test.py::McpToolsTest::test_create_mcp_tool_error_handling
FAILED genai_processors/tests/mcp_test.py::McpToolsTest::test_create_mcp_tool_image_content0
FAILED genai_processors/tests/mcp_test.py::McpToolsTest::test_create_mcp_tool_image_content1
FAILED genai_processors/tests/mcp_test.py::McpToolsTest::test_create_mcp_tool_image_content2
FAILED genai_processors/tests/mcp_test.py::McpToolsTest::test_create_mcp_tool_image_content3
FAILED genai_processors/tests/mcp_test.py::McpToolsTest::test_create_mcp_tool_image_content4
FAILED genai_processors/tests/mcp_test.py::McpToolsTest::test_create_mcp_tool_multiple_content_blocks
9 failed, 529 passed, 4 warnings, 18 subtests passed in 155.06s (0:02:35)
```

</details>

## Not tested here

The optional `contrib` package (LangChain integration) was not tested. The voice-activity test needs `setuptools` older than 81, which still ships `pkg_resources`.

## Agent Stack guide check

The first quick start used `content_api.stream_content`, which does not exist (it lives in `streams`). Fixed: the new example with a `part_processor_function` chained to `GenaiModel` runs through to the Gemini API.
