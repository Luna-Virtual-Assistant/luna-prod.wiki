# Padrão Factory
## Código:

```python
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

# Padrão Adapter
## Código:

```python 
from services.youtube.interface import VideoPlayerInterface
import pywhatkit


class YoutubeVideoPlayerAdapter(VideoPlayerInterface):
    
        def play_video(self, video_title: str) -> None:
            pywhatkit.playonyt(video_title)         
```

## Aplicação: A classe YoutubeVideoPlayerAdapter implementa a interface VideoPlayerInterface para que possa ser usado como um reprodutor de vídeo padrão, adaptando a funcionalidade do pywhatkit para tocar vídeos no YouTube às operações gerais de um reprodutor de vídeo.
Justificativa:
- **Compatibilidade de interface:** Permite que o código que usa o VideoPlayerInterface funcione com diferentes tipos de reprodutores de vídeo, incluindo aqueles que requerem adaptação de sua interface original.
- **Reutilização:** Facilita a integração de novos serviços de vídeo, como o YouTube, sem modificar a lógica de controle de vídeo existente.
- **Flexibilidade:** Novos adaptadores podem ser criados para diferentes serviços de vídeo, mantendo a mesma interface, promovendo uma arquitetura mais flexível e modular.

# Conclusão
A combinação dos padrões Factory e Adapter proporciona um sistema flexível e escalável para a criação e utilização de diferentes tipos de reprodutores de vídeo. A Factory simplifica a criação e gerenciamento de diferentes reprodutores, enquanto o Adapter permite a integração de serviços com interfaces distintas, mantendo a compatibilidade e reutilização de código. Isso garante que o sistema possa crescer e se adaptar facilmente a novas necessidades e tecnologias.


