## Processo de auditoria
```python
def __save_to_history(self, command: str, response: str) -> None:
        data = {
            "command": command,
            "response": response
        }
        stringified_response = json.dumps(data)
        publish(text=stringified_response, topic="/history")
        return
```