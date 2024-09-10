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
Ao publicar no topico */history*, o serviço **history-core** recebe o texto publicado e o insere no banco de dados.
Esse processo é feito para todo e qualquer comando recebido ou respondido pela Luna.