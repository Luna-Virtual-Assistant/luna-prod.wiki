# Padrão Factory
## Código:

```bash
from services.youtube.adapter import YoutubeVideoPlayerAdapter
from services.youtube.interface import VideoPlayerInterface


class VideoPlayerFactory:
    
    @staticmethod
    def get_video_player(player_type: str) -> VideoPlayerInterface:
        if player_type == "youtube":
            return YoutubeVideoPlayerAdapter()
        else:
            raise ValueError(f"Player type {player_type} is not supported.")
```

## Aplicação: A classe VideoPlayerFactory cria instâncias de diferentes tipos de reprodutores de vídeo, neste caso especificamente um adaptador para o YouTube.
### Justificativa:
- **Encapsulamento da lógica de criação:** Centraliza a lógica de criação de objetos, facilitando a adição de novos tipos de reprodutores de vídeo no futuro.
- **Simplicidade no uso:** Os clientes da fábrica não precisam saber detalhes sobre a implementação dos diferentes tipos de reprodutores de vídeo, apenas o tipo necessário.
- **Manutenção e extensibilidade:** Adicionar novos reprodutores de vídeo ou modificar os existentes é simplificado e não afeta o código do cliente.
