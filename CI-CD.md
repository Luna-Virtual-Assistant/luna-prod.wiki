```yml
# Nome do Workflow
name: Build and Test Docker Compose

# Eventos que disparam o workflow
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

# Definição dos jobs
jobs:
  build:
    # Ambiente em que o job será executado
    runs-on: ubuntu-latest

    steps:
    # 1. Checkout do código
    - name: Checkout code
      uses: actions/checkout@v3
      with:
        submodules: true  # Inclui submódulos no checkout
        token: ${{ secrets.GH_TOKEN }}  # Autenticação com token

    # 2. Configuração do Docker Buildx
    - name: Set up Docker
      uses: docker/setup-buildx-action@v2

    # 3. Instalação do Docker Compose
    - name: Set up Docker Compose
      run: sudo apt-get update && sudo apt-get install -y docker-compose

    # 4. Build e start do Docker Compose
    - name: Build and start Docker Compose
      run: |
        docker compose -f docker-compose.yml build  # Constrói os serviços
        docker compose -f docker-compose.yml up -d  # Inicia os serviços em segundo plano
        docker compose -f docker-compose.yml ps     # Verifica o status dos contêineres

    # 5. Espera pelos serviços Docker estarem prontos
    - name: Wait for Docker Compose services to be ready
      run: sleep 30  # Tempo de espera ajustável

    # 6. Instalação de dependências Python para o serviço Luna
    - name: Install Python dependencies for Luna
      run: |
        python3 -m venv venv_luna  # Criação de ambiente virtual
        source venv_luna/bin/activate  # Ativação do ambiente
        pip install -r luna/requirements.txt  # Instalação das dependências
        nohup python luna/main.py &  # Execução em segundo plano

    # 7. Instalação de dependências Python para o serviço TTS
    - name: Install Python dependencies for TTS
      run: |
        python3 -m venv venv_tts  # Criação de ambiente virtual
        source venv_tts/bin/activate  # Ativação do ambiente
        pip install -r tts-core/requirements.txt  # Instalação das dependências
        nohup python tts-core/main.py &  # Execução em segundo plano

    # 8. Instalação de dependências Python para o serviço SR
    - name: Install Python dependencies for SR
      run: |
        sudo apt-get update
        sudo apt-get install -y portaudio19-dev  # Instalação de dependência do SO
        python3 -m venv venv_sr  # Criação de ambiente virtual
        source venv_sr/bin/activate  # Ativação do ambiente
        pip install -r sr-core/requirements.txt  # Instalação das dependências
        nohup python sr-core/main.py &  # Execução em segundo plano

    # 9. Execução do teste de integração para Schedule-Core
    - name: Run integration test for Schedule-Core
      run: |
        sudo apt-get install -y python3-pip  # Instalação do pip
        pip install requests  # Instalação da biblioteca requests
        python3 tests/test-schedule.py  # Execução do script de teste

    # 10. Derrubar os contêineres Docker
    - name: Bring down Docker Compose
      run: |
        docker compose -f docker-compose.yml down  # Encerra os serviços
```