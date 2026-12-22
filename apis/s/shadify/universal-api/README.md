# <img src="https://images.mindcloud.co/apps/icons/shadify_1777639467575.png" alt="Shadify logo" width="28" height="28"> Shadify: Universal API

Generate and validate puzzle data using the open-source Shadify public REST API, including Sudoku, Takuzu, Set, math, Schulte tables, Minesweeper, word search, anagrams, countries quizzes, Camp, Kuromasu, and memory grids.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shadify/latest
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://shadify.yurace.pro/
- **Vendor API docs:** https://shadify.yurace.pro/documentation.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Generate Addition Expression](actions/generate-addition-expression.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shadify/actions/generate-addition-expression/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Anagram

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Anagram](actions/generate-anagram.md) | read | Retrieves a random anagram from Shadify. |

### Camp Puzzle

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Camp Puzzle](actions/generate-camp-puzzle.md) | read | Retrieves a random Camp puzzle from Shadify. |

### Camp Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Camp Puzzle](actions/verify-camp-puzzle.md) | read | Retrieves a Camp validation result from Shadify. |

### Country Quiz

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Capital Quiz](actions/generate-capital-quiz.md) | read | Retrieves a capital quiz from Shadify. |
| [Generate Country Quiz](actions/generate-country-quiz.md) | read | Retrieves a country quiz from Shadify. |

### Kuromasu Puzzle

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Kuromasu Puzzle](actions/generate-kuromasu-puzzle.md) | read | Retrieves a random Kuromasu puzzle from Shadify. |

### Kuromasu Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Kuromasu Puzzle](actions/verify-kuromasu-puzzle.md) | read | Retrieves a Kuromasu validation result from Shadify. |

### Math Expression

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Addition Expression](actions/generate-addition-expression.md) | read | Retrieves a random addition expression from Shadify. |
| [Generate Division Expression](actions/generate-division-expression.md) | read | Retrieves a random division expression from Shadify. |
| [Generate Multiplication Expression](actions/generate-multiplication-expression.md) | read | Retrieves a random multiplication expression from Shadify. |
| [Generate Subtraction Expression](actions/generate-subtraction-expression.md) | read | Retrieves a random subtraction expression from Shadify. |

### Memory Grid

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Memory Grid](actions/generate-memory-grid.md) | read | Retrieves a random memory grid from Shadify. |

### Minesweeper Field

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Minesweeper Field](actions/generate-minesweeper-field.md) | read | Retrieves a random Minesweeper field from Shadify. |

### Quadratic Equation

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Quadratic Equation](actions/generate-quadratic-equation.md) | read | Retrieves a random quadratic equation from Shadify. |

### Schulte Table

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Schulte Table](actions/generate-schulte-table.md) | read | Retrieves a random Schulte table from Shadify. |

### Set Game

| Action | Operation | Description |
| --- | --- | --- |
| [Load Set Game State](actions/load-set-game-state.md) | read | Retrieves a Set game state from Shadify. |
| [Start Set Game](actions/start-set-game.md) | read | Retrieves a new Set game state from Shadify. |

### Sudoku Puzzle

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Sudoku Puzzle](actions/generate-sudoku-puzzle.md) | read | Retrieves a random Sudoku puzzle from Shadify. |

### Sudoku Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Sudoku Grid](actions/verify-sudoku-grid.md) | read | Retrieves a Sudoku validation result from Shadify. |
| [Verify Sudoku String](actions/verify-sudoku-string.md) | read | Retrieves a Sudoku validation result from Shadify. |

### Takuzu Puzzle

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Takuzu Puzzle](actions/generate-takuzu-puzzle.md) | read | Retrieves a random Takuzu puzzle from Shadify. |

### Takuzu Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Takuzu Grid](actions/verify-takuzu-grid.md) | read | Retrieves a Takuzu validation result from Shadify. |
| [Verify Takuzu String](actions/verify-takuzu-string.md) | read | Retrieves a Takuzu validation result from Shadify. |

### Word Search Grid

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Word Search Grid](actions/generate-word-search-grid.md) | read | Retrieves a random word search grid from Shadify. |

