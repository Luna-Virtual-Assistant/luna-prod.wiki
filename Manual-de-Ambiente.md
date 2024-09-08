# Requisitos

- Docker
- Docker Compose
- Python
- NodeJS
- yarn
- Git

# Clonando o repositório

Através do link https://github.com/Luna-Virtual-Assistant/luna-prod faça o clone do repositório, com:

```bash
git clone git@github.com:Luna-Virtual-Assistant/luna-prod.git
```

# Clonando submodules

Acesse o diretório que foi clonado e siga o passo a passo para clonar os submodules

```bash
cd luna-prod
git submodule init
git submodule update --recursive
```

Com isso, todos os repositórios da Luna já estarão disponíveis em seu ambiente.

# Rodando o projeto

## Serviços Dockerizados
Grande parte dos módulos da Luna estão em containers, portanto, para rodá-los você pode utilizar o Docker Compose.

```bash
cd luna-prod
sudo docker compose up --build
```

Se tudo correr bem, você terá rodando em seu ambiente docker os seguintes serviços:
1. Web Core
2. Schedule Core
3. AI Core
4. History Core
5. Postgres
6. Mosquitto
7. PgHero

## Serviços Não-Dockerizados

Agora, faltam os serviços não-dockerizados, que são:
1. Luna
2. Text-to-Speech
3. Speech-Recognition
4. Whatsapp Core

Para isso, você deve entrar no repositório de cada um por vez e seguir:

### Whatsapp

```bash
cd whatsapp-core
cp .env.template .env
```

No arquivo `.env` ajuste as variáveis de ambiente de acordo com a do seu sistema.

Com as variáveis configuradas: 

```bash
yarn
yarn start
```

### Luna

```bash
cd luna
cp .env.template .env
```

No arquivo `.env` ajuste as variáveis de ambiente de acordo com a do seu sistema.

Com as variáveis configuradas: 

```bash
python -m venv .venv
source .venv/bin/activate # Linux
pip install -r requirements.txt
python main.py
```

### Text-to-Speech

```bash
cd tts-core
cp .env.template .env
```

No arquivo `.env` ajuste as variáveis de ambiente de acordo com a do seu sistema.

Com as variáveis configuradas: 

```bash
python -m venv .venv
source .venv/bin/activate # Linux
pip install -r requirements.txt
python main.py
```

### Speech Recognition

```bash
cd sr-core
cp .env.template .env
```

No arquivo `.env` ajuste as variáveis de ambiente de acordo com a do seu sistema.

Com as variáveis configuradas: 

```bash
python -m venv .venv
source .venv/bin/activate # Linux
pip install -r requirements.txt
python main.py
```

# Gerenciamento do Banco de Dados

Para gerir o banco de dados você pode utilizar qualquer ferramenta que faça conexão com o banco disponível, como PgAdmin, DataGrip e afins.

# Possiveis problemas
- Caso encontre algum erro relacionado ao `pyaudio`, é necessário que faça a reinstalação dele no seu ambiente com `pip install -U pyaudio`
- Ao rodar `docker compose up --build` e receber algum erro como esse: 
```bash
Error response from daemon: driver failed programming external connectivity on endpoint postgres (61da8fa02e33ef1899cb973101b6aa0cbf20b3d01ec16a515460eeb339bcbafe): failed to bind port 0.0.0.0:5432/tcp: Error starting userland proxy: listen tcp4 0.0.0.0:5432: bind: address already in use
```
Significa que já existe uma instância do Postgres rodando na sua máquina, portanto, é necessário que a pare. Em um ambiente Linux, tente algo como: `sudo systemctl stop postgresql` e tente novamente.


# Considerações Finais

Aqui finalizamos o passo-a-passo para rodar a Luna, para utilizar os serviços você pode usar um cliente HTTP de uso geral como Postman ou Insomnia para testar as APIs (para testar o protocolo MQTT, somente o Postman terá suporte)

## Listagem de URLs
- Web: http://localhost:3000
- Whatsapp: http://localhost:7000
- Schedule: http://localhost:5000
- PgHero: http://localhost:8080