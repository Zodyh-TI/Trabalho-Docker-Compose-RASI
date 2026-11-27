# Trabalho-Docker-Compose-RASI
Atividade solicitada



# Trabalho de RASI — Docker e Docker Compose

**Instituto Federal de São Paulo — IFSP**  
**Campus Campos do Jordão**

**Disciplina:** Redes e Administração de Sistemas (RASI)  
**Professor:** Cesar Augusto de Moraes Costa

**Integrantes:**
- Mateus Felippe
- Marco Aurélio

---

## 1. Objetivo do projeto

Este projeto tem como objetivo desenvolver um ambiente de aplicação web utilizando Docker e Docker Compose, demonstrando na prática conceitos de virtualização, administração de sistemas, containerização e comunicação entre serviços.

O ambiente foi preparado utilizando o **Lubuntu 26.04 Desktop AMD64**, instalado em uma máquina virtual por meio do VirtualBox.

A aplicação foi desenvolvida em Python utilizando o framework Flask e integrada a um banco de dados MySQL e a um servidor web Apache.

O Docker Compose é utilizado para gerenciar os três serviços de maneira integrada.

## 2. Tecnologias utilizadas

- Lubuntu 26.04 Desktop AMD64
- Oracle VirtualBox
- OpenSSH Server
- Docker Engine
- Docker Compose
- Python 3.14-slim
- Flask 3.1.2
- MySQL 8.0
- MySQL Connector for Python
- Apache HTTP Server 2.4
- Git e GitHub

## 3. Arquitetura do projeto

A aplicação é composta por três serviços executados em containers independentes.

**MySQL (`db`)**

Responsável pelo armazenamento dos dados da aplicação. Utiliza um volume persistente para preservar as informações.

**Flask (`flask`)**

Responsável pela aplicação web desenvolvida em Python, processamento das rotas e comunicação com o banco de dados.

**Apache (`server`)**

Responsável por receber as requisições HTTP e encaminhá-las para a aplicação Flask por meio de um proxy reverso.

### Fluxo de comunicação

```text
             USUÁRIO
                |
                v
          NAVEGADOR WEB
                |
                | HTTP - Porta 80
                v
       +-------------------+
       |      APACHE       |
       |     httpd:2.4     |
       |   Proxy Reverso   |
       +-------------------+
                |
                | Rede Docker
                v
       +-------------------+
       |       FLASK       |
       | Python 3.14-slim  |
       |   Porta 5000      |
       +-------------------+
                |
                | Rede Docker
                v
       +-------------------+
       |       MYSQL       |
       |     mysql:8.0     |
       |   Porta 3306      |
       +-------------------+
                |
                v
          mysql_data
       Volume persistente
```

## 4. Estrutura do projeto

A organização dos arquivos é apresentada abaixo:

```text
projeto-flask/
│
├── app.py
│
├── requirements.txt
│
├── Dockerfile
│
├── compose.yaml
│
├── .env
│
├── .gitignore
│
└── httpd.conf
```

Descrição dos principais arquivos:

- `app.py`: código principal da aplicação Flask.
- `requirements.txt`: dependências Python necessárias.
- `Dockerfile`: instruções para construir a imagem da aplicação.
- `compose.yaml`: configuração dos três serviços Docker.
- `.env`: variáveis de ambiente e credenciais do MySQL.
- `.gitignore`: arquivos que não devem ser enviados ao GitHub.
- `httpd.conf`: configuração do Apache e do proxy reverso.

**Observação:** o arquivo `.env` não deve ser publicado no repositório, pois contém credenciais de acesso ao banco de dados.

## 5. Preparação do ambiente

Inicialmente, foi criada uma máquina virtual utilizando o Oracle VirtualBox, com a ISO `lubuntu-26.04-desktop-amd64.iso`.

Após a instalação do sistema operacional, foram realizadas as atualizações:

```bash
sudo apt update
```

```bash
sudo apt full-upgrade -y
```

Em seguida, foram instalados os utilitários necessários:

```bash
sudo apt install curl wget git nano tree ca-certificates openssh-server -y
```

## 6. Configuração do acesso SSH

Para permitir o gerenciamento remoto da máquina virtual pelo terminal do Windows, foi instalado e iniciado o serviço OpenSSH.

```bash
sudo systemctl enable ssh
```

```bash
sudo systemctl start ssh
```

Para verificar o funcionamento:

```bash
sudo systemctl status ssh
```

O endereço IP da máquina virtual foi identificado utilizando:

```bash
hostname -I
```

A conexão pelo PowerShell do Windows foi realizada com:

```bash
ssh aluno@IP-DA-VM
```

Substitua `aluno` pelo usuário criado no Lubuntu e `IP-DA-VM` pelo endereço IP real da máquina virtual.

## 7. Instalação do Docker

A instalação foi realizada utilizando o repositório oficial do Docker para Ubuntu.

Primeiramente, foram instaladas as dependências:

```bash
sudo apt install ca-certificates curl -y
```

Criação da pasta de chaves:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

Download da chave oficial:

```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
```

Configuração das permissões:

```bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Adição do repositório:

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

Atualização dos repositórios:

```bash
sudo apt update
```

Instalação dos componentes do Docker:

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```

Inicialização automática:

```bash
sudo systemctl enable docker
```

```bash
sudo systemctl start docker
```

Verificação das versões:

```bash
docker --version
```

```bash
docker compose version
```

Para testar a instalação, foi executado:

```bash
docker run hello-world
```

O comando baixa e executa uma imagem de teste, confirmando o funcionamento do Docker.

## 8. Criação da aplicação Flask

A pasta do projeto foi criada utilizando:

```bash
mkdir ~/projeto-flask
```

```bash
cd ~/projeto-flask
```

Foram criados os arquivos principais:

```bash
touch app.py requirements.txt Dockerfile
```

O arquivo `requirements.txt` contém as dependências iniciais:

```text
Flask==3.1.2
```

### Dockerfile

A imagem da aplicação utiliza obrigatoriamente a imagem base `python:3.14-slim`.

```dockerfile
FROM python:3.14-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

Para baixar a imagem Python:

```bash
docker pull python:3.14-slim
```

Para construir a imagem da aplicação:

```bash
docker build -t flask-app .
```

Para executar o container individual:

```bash
docker run -d -p 5000:5000 --name meu-flask flask-app
```

A aplicação pode ser testada pelo navegador utilizando:

```text
http://IP-DA-VM:5000
```

Essa etapa representa a primeira execução da aplicação, antes da integração com o Docker Compose.

## 9. Integração com MySQL

Para integrar o Flask ao MySQL, foram adicionadas as dependências:

```text
Flask==3.1.2
mysql-connector-python
```

A aplicação utiliza variáveis de ambiente para receber as configurações de conexão com o banco de dados.

As principais configurações são:

```text
DB_HOST=db
DB_PORT=3306
DB_NAME=meu_banco
DB_USER=flaskuser
```

A senha é recebida por meio da variável `DB_PASSWORD`, definida no ambiente do container.

O nome `db` corresponde ao serviço MySQL definido no arquivo `compose.yaml`.

## 10. Configuração das variáveis de ambiente

Foi criado o arquivo `.env` na raiz do projeto.

Exemplo de configuração:

```dotenv
MYSQL_ROOT_PASSWORD=SuaSenhaRoot
MYSQL_PASSWORD=SuaSenhaFlask
```

As senhas devem ser substituídas por credenciais próprias.

O arquivo `.gitignore` foi configurado para impedir o envio de arquivos sensíveis e temporários:

```gitignore
.env
__pycache__/
*.pyc
```

Para proteger o arquivo de credenciais:

```bash
chmod 600 .env
```

## 11. Configuração do Docker Compose

O arquivo `compose.yaml` define os três serviços da aplicação.

O serviço `db` utiliza a imagem MySQL 8.0, cria o banco `meu_banco` e utiliza um volume chamado `mysql_data`.

O serviço `flask` constrói sua imagem a partir do Dockerfile e recebe as configurações necessárias para estabelecer conexão com o banco de dados.

O serviço `server` utiliza Apache HTTP Server 2.4 e publica a porta 80 da máquina virtual.

A configuração também utiliza um healthcheck para verificar se o MySQL está pronto antes da inicialização do Flask.

Para validar a configuração:

```bash
docker compose config
```

Para iniciar os serviços:

```bash
docker compose up -d --build
```

Para verificar os containers:

```bash
docker compose ps
```

O resultado esperado é a apresentação dos três serviços: `db`, `flask` e `server`.

## 12. Configuração do Apache

O Apache foi configurado para funcionar como proxy reverso, encaminhando as requisições recebidas pela porta 80 para o serviço Flask.

As principais diretivas utilizadas são:

```apache
ProxyRequests Off

ProxyPreserveHost On

ProxyPass / http://flask:5000/

ProxyPassReverse / http://flask:5000/
```

O arquivo de configuração utilizado é `httpd.conf`.

Dessa maneira, o usuário acessa a aplicação pelo Apache, enquanto a comunicação com o Flask acontece pela rede interna do Docker Compose.

## 13. Banco de dados e cadastro de alunos

Após a inicialização dos serviços, foi realizada a conexão com o MySQL:

```bash
docker compose exec db mysql -u flaskuser -p meu_banco
```

Dentro do MySQL, foi criada a tabela de alunos:

```sql
CREATE TABLE IF NOT EXISTS alunos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL
);
```

Foram inseridos registros de exemplo:

```sql
INSERT INTO alunos (nome)
VALUES
('Ana'),
('Bruno'),
('Carla');
```

Para consultar os registros:

```sql
SELECT * FROM alunos;
```

A aplicação Flask utiliza essa tabela para apresentar os dados na rota `/alunos`.

Os comandos de criação e inserção devem ser executados somente quando necessário, evitando a duplicação dos registros.

## 14. Rotas da aplicação

A aplicação possui quatro rotas principais:

**Página inicial**

```text
/
```

Apresenta a página inicial e os links para as demais páginas.

**Sobre**

```text
/sobre
```

Apresenta informações sobre a aplicação e as tecnologias utilizadas.

**Contato**

```text
/contato
```

Apresenta informações relacionadas ao projeto e à instituição.

**Alunos**

```text
/alunos
```

Realiza uma consulta ao MySQL e apresenta os alunos cadastrados.

O acesso pelo navegador é realizado utilizando:

```text
http://IP-DA-VM/
```

O IP deve ser substituído pelo endereço real da máquina virtual.

## 15. Testes e validação

Para verificar o funcionamento da arquitetura, foram utilizados os seguintes comandos:

Verificar os serviços:

```bash
docker compose ps
```

Consultar os logs do Flask:

```bash
docker compose logs flask
```

Consultar os logs do MySQL:

```bash
docker compose logs db
```

Consultar os logs do Apache:

```bash
docker compose logs server
```

Testar a página inicial pelo terminal:

```bash
curl -i http://localhost/
```

Testar a rota Sobre:

```bash
curl -i http://localhost/sobre
```

Testar a rota Contato:

```bash
curl -i http://localhost/contato
```

Testar a consulta dos alunos:

```bash
curl -i http://localhost/alunos
```

A resposta HTTP `200 OK` indica que a requisição foi atendida com sucesso.

## 16. Persistência dos dados

O projeto utiliza o volume nomeado `mysql_data`, montado no diretório `/var/lib/mysql` do container MySQL.

Essa configuração permite preservar os dados do banco mesmo quando os containers são removidos e recriados.

Para parar e remover os containers:

```bash
docker compose down
```

Para iniciar novamente:

```bash
docker compose up -d
```

Depois, os registros podem ser consultados novamente para verificar a persistência.

**Importante:** não utilizar `docker compose down -v` quando o objetivo for preservar os dados, pois essa opção remove também os volumes nomeados do projeto.

## 17. Principais comandos Docker Compose

Iniciar os serviços:

```bash
docker compose up -d
```

Construir a imagem e iniciar os serviços:

```bash
docker compose up -d --build
```

Verificar os serviços:

```bash
docker compose ps
```

Visualizar os logs:

```bash
docker compose logs
```

Acompanhar os logs continuamente:

```bash
docker compose logs -f
```

Reiniciar o Apache:

```bash
docker compose restart server
```

Parar os serviços:

```bash
docker compose stop
```

Remover containers e rede:

```bash
docker compose down
```

## 18. Publicação no GitHub

Para publicar o projeto, foi utilizado o Git.

Inicialização do repositório:

```bash
git init
```

Adicionar os arquivos:

```bash
git add .
```

Criar o commit:

```bash
git commit -m "Trabalho RASI - Docker e Docker Compose"
```

Definir a branch principal:

```bash
git branch -M main
```

Adicionar o repositório remoto:

```bash
git remote add origin https://github.com/SEU_USUARIO/trabalho-rasi-docker.git
```

Enviar os arquivos:

```bash
git push -u origin main
```

O arquivo `.env` deve permanecer fora do repositório.

## 19. Conclusão

O desenvolvimento deste projeto permitiu compreender a utilização do Docker e Docker Compose na criação e administração de ambientes baseados em containers.

A integração entre Apache, Flask e MySQL demonstrou como diferentes serviços podem trabalhar em conjunto por meio de uma rede interna, mantendo suas responsabilidades separadas.

Também foi possível compreender a importância das variáveis de ambiente, dos volumes persistentes e das ferramentas de administração de sistemas.

O projeto demonstra uma estrutura básica de aplicação web containerizada, permitindo sua execução, manutenção e evolução por meio do Docker Compose.

---

## 20. Autores

**Mateus Felippe e Marco Aurélio**

Instituto Federal de São Paulo — IFSP  
Campus Campos do Jordão

Disciplina: Redes e Administração de Sistemas (RASI)  
Professor: Cesar Augusto de Moraes Costa

---

## Referências

- Docker Documentation: https://docs.docker.com/
- Docker Engine — Ubuntu: https://docs.docker.com/engine/install/ubuntu/
- Docker Compose: https://docs.docker.com/compose/
- Lubuntu: https://lubuntu.me/
- Flask Documentation: https://flask.palletsprojects.com/
- MySQL Documentation: https://dev.mysql.com/doc/
- Apache HTTP Server Documentation: https://httpd.apache.org/docs/2.4/
