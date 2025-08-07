# Guia Definitivo de Git e Github

## Criando um Repositório

- 1º Passo - Instalar o Git (software de versionamento local)

- 2º Passo - Configurar o Git (Terminal)
    - git config --global.user.name "Username"
    - git config --global user.email "user@email.com'

- 3º Passo - Iniciar meu versionamento dentro da pasta do projeto
    - git init (dentro da pasta do projeto)

- 4º Passo - Criar um repositório online (Github)
    - Criar no Github

- 5º Passo - Linkar meu repositório local com meu repositório online (Git <-> Github)
    - git remote add origin +url
    - git remote get-url origin (retorna link do repositório)
    - git remote set-url origin +url (seta o link do repositório)

- 6º Passo - adicionar arquivos ao versionamento
    - git add +nomeDoArquivo
    - git add . (adicionar todos os arquivos)

- 7º Passo - Criar o commit (versionamento local)
    - git commit -m "msg"

- 8º Passo - Sincronização local -> remoto
    - git push -u origin main

- 9º Passo - Clonando um repositório remoto
    - git clone +url

- 10º Passo - Atualizar arquivos locais com os da nuvem
    - git pull origin main

## Criando um Versionamento colaborativo