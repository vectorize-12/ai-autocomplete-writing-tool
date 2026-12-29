# API

## POST /suggest
The frontend sends the text written so far. The backend returns a suggested continuation.

### Request
```json
{
  "text": "The main benefit of renewable energy is",
  "instruction": ""
}
```

- `text` (required): the writing before the cursor
- `instruction` (optional): guidance from the user, for guided writing

### Response
```json
{
  "suggestion": " that it reduces our reliance on fossil fuels."
}
```

An empty `suggestion` means there is nothing to show.
