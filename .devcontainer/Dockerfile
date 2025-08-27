FROM mcr.microsoft.com/devcontainers/base:ubuntu

# Instala dependências do Flutter + ferramentas úteis
RUN apt-get update && apt-get install -y \
    git curl unzip xz-utils zip libglu1-mesa npm \
    && rm -rf /var/lib/apt/lists/*

# Define variáveis do Flutter
ENV FLUTTER_HOME=/usr/local/flutter
ENV PATH="${FLUTTER_HOME}/bin:${PATH}"

# Instala o Flutter no diretório /usr/local/flutter
RUN git clone https://github.com/flutter/flutter.git -b stable ${FLUTTER_HOME} \
    && chown -R vscode:vscode ${FLUTTER_HOME}

# Ativa o Flutter Web
RUN su vscode -c "flutter config --enable-web"

# Instala servidor HTTP simples
RUN npm install -g http-server

# Define o diretório de trabalho padrão
WORKDIR /workspaces
