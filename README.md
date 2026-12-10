# 🐾 VetAmigos

### Sistema de Gestão de Clínica Veterinária

Projeto académico desenvolvido em **Python**, com aplicações de linha de comandos (CLI), interface gráfica **Tkinter** e aplicação web **Flask**.

O VetAmigos foi desenvolvido em equipa, no âmbito do **Curso de Python do IEFP**, e integra o meu portefólio de desenvolvimento de software.

**Tecnologias principais:** Python · Flask · Tkinter · SQLite · SQLAlchemy · Bootstrap 5 · JWT · bcrypt · pytest

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-Web_App-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white)](https://sqlite.org/)

---

## 📖 Sobre o projeto

O **VetAmigos** é um sistema de gestão para clínicas veterinárias, concebido para organizar processos administrativos e clínicos numa única aplicação.

O projeto permite gerir informações de clientes, animais, funcionários, consultas, vacinação, medicamentos, receitas, faturação e relatórios.

Foi desenvolvido utilizando uma arquitetura modular, com separação entre modelos, serviços, repositórios, controladores e interfaces de utilização.

A aplicação disponibiliza três formas de interação:

- **Web (Flask):** interface responsiva acessível através do navegador.
- **Desktop (Tkinter):** interface gráfica para operações da clínica.
- **CLI:** aplicação de linha de comandos para utilização através do terminal.

As três interfaces não disponibilizam necessariamente as mesmas funcionalidades. Alguns módulos da versão Tkinter ainda não possuem uma janela gráfica própria.

---

## 📸 Demonstração visual

### 1. Página inicial

Painel de boas-vindas com informações sobre a sessão autenticada, indicadores da clínica e acesso rápido ao perfil do funcionário.

![Página inicial do VetAmigos](docs/screenshots/homepage.png)

### 2. Autenticação

Interface de login dos funcionários, desenvolvida com Flask e Bootstrap 5.

![Login web do VetAmigos](docs/screenshots/login-web.png)

### 3. Gestão de animais

Ficha individual de um animal, com informações gerais, fotografia, histórico de consultas e dados do proprietário.

![Ficha de animal no VetAmigos](docs/screenshots/ficha-animal.png)

### 4. Relatórios da clínica

Painel administrativo com indicadores de atividade, estado das consultas, vacinação, stock de medicamentos e informações financeiras.

![Relatórios administrativos do VetAmigos](docs/screenshots/relatorios.png)

---

## ⚙️ Funcionalidades principais

### Gestão de funcionários e autenticação

- Registo e autenticação de funcionários.
- Diferenciação de perfis e permissões.
- Gestão de contas de funcionários.
- Proteção de operações sensíveis.
- Autenticação multifator na aplicação Python.
- Gestão de sessões autenticadas.

### Gestão de clientes

- Registo e consulta de dados de clientes.
- Atualização de informações.
- Associação de clientes aos animais.

### Gestão de animais

- Registo e atualização de animais.
- Consulta de fichas individuais.
- Upload de fotografias.
- Arquivo lógico de animais.
- Histórico de consultas.
- Informação do respetivo proprietário.

### Gestão de consultas

- Agendamento de consultas.
- Associação de animais e veterinários.
- Registo de data, hora e motivo.
- Consulta de histórico e estado.
- Validação de dados do agendamento.

### Operações clínicas

- Gestão de vacinação.
- Gestão de medicamentos.
- Registo de receitas.
- Consulta de informações clínicas.

### Faturação e relatórios

- Gestão de documentos de faturação.
- Consulta de indicadores administrativos.
- Resumos financeiros.
- Relatórios de atividade clínica.
- Identificação de medicamentos com stock baixo.
- Acompanhamento de vacinação.

---

## 🏗️ Arquitetura

A aplicação Python utiliza uma organização baseada em MVC e separação de responsabilidades.

Os principais componentes incluem:

- **Models:** representação das entidades do sistema.
- **Repositories:** acesso e operações sobre os dados.
- **Services:** regras de negócio e validações.
- **Controllers:** coordenação das operações.
- **Views:** interfaces CLI e Tkinter.

A aplicação web utiliza Flask, templates Jinja2 e componentes específicos para a persistência e autenticação.

### Estrutura do repositório

```text
vetamigos-python/
├── db/
├── docs/
│   ├── screenshots/
│   │   ├── homepage.png
│   │   ├── login-web.png
│   │   ├── ficha-animal.png
│   │   └── relatorios.png
│   └── uml/
├── scripts/
├── src/
│   ├── controllers/
│   ├── models/
│   ├── repositories/
│   ├── services/
│   ├── views/
│   ├── rbac.py
│   └── seguranca_controllers.py
├── templates/
├── tests/
├── app.py
├── main.py
├── main_gui.py
├── api_animais.py
├── forms.py
├── models.py
├── requirements.txt
├── .env.example
└── README.md
```

---

## 🔐 Segurança

O VetAmigos integra mecanismos de segurança específicos para as aplicações Python e web.

### Autenticação e sessões

Na aplicação Python:

- Hash de palavras-passe com **bcrypt**.
- Verificação de credenciais através de `bcrypt.checkpw()`.
- Utilização de **JWT** para sessões autenticadas.
- Expiração configurável dos tokens, com duração padrão de 8 horas.
- Validação da assinatura e expiração dos tokens.
- Revogação da sessão no logout.
- Autenticação multifator através de códigos TOTP.

### Controlo de acesso RBAC

As permissões são definidas de acordo com o perfil de funcionário:

- **Proprietário**
- **Médico Veterinário**
- **Rececionista**

Os módulos de gestão de funcionários e relatórios são reservados ao perfil Proprietário no sistema RBAC da aplicação Python.

### Segurança web

A aplicação Flask utiliza:

- Flask-Login para autenticação e sessões web.
- Proteção de rotas por perfil.
- Flask-WTF e proteção CSRF.
- Verificação de acesso a páginas e endpoints.

**Nota:** a autenticação web e a autenticação JWT da aplicação desktop utilizam mecanismos de sessão distintos.

---

## 🌐 API REST

A aplicação inclui uma API REST para gestão de animais.

| Método | Endpoint | Operação |
|---|---|---|
| GET | `/api/animais` | Listar animais |
| GET | `/api/animais/<id>` | Consultar animal |
| POST | `/api/animais` | Registar animal |
| PUT | `/api/animais/<id>` | Atualizar animal |
| DELETE | `/api/animais/<id>` | Arquivar animal |

Os endpoints exigem autenticação e as operações que modificam dados possuem proteção CSRF.

---

## 🧰 Tecnologias utilizadas

| Categoria | Tecnologias |
|---|---|
| Linguagem | Python |
| Backend web | Flask |
| ORM | Flask-SQLAlchemy |
| Base de dados | SQLite |
| Frontend | HTML, CSS, JavaScript |
| Interface web | Bootstrap 5, Bootstrap Icons, Jinja2 |
| Interface desktop | Tkinter |
| Autenticação web | Flask-Login, Flask-WTF |
| Segurança desktop | bcrypt, PyJWT, pyotp |
| Testes | unittest, pytest |
| Controlo de versões | Git, GitHub |
| Diagramas | UML, Draw.io |

---

## 🚀 Instalação

### 1. Clonar o repositório

```bash
git clone https://github.com/DanielCardosoSilva/vetamigos-python.git
cd vetamigos-python
```

### 2. Criar ambiente virtual

No Windows PowerShell:

```powershell
python -m venv .venv
```

### 3. Instalar dependências

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 4. Configurar variáveis de ambiente

Criar o ficheiro `.env` a partir do exemplo:

```powershell
Copy-Item .env.example .env
```

Gerar chaves locais aleatórias:

```powershell
.\.venv\Scripts\python.exe -c "from dotenv import set_key; import secrets; set_key('.env', 'VETAMIGOS_FLASK_SECRET', secrets.token_urlsafe(48)); set_key('.env', 'VETAMIGOS_SECRET', secrets.token_urlsafe(48))"
```

O ficheiro `.env` deve permanecer privado e não deve ser enviado para o GitHub.

A duração do JWT pode ser configurada através de `VETAMIGOS_EXPIRY_HOURS`, sendo 8 horas o valor padrão.

### 5. Base de dados

As aplicações inicializam as tabelas necessárias durante o arranque, de acordo com as suas configurações.

Para bases de dados web anteriores à implementação do agendamento, existe o script:

```powershell
.\.venv\Scripts\python.exe scripts/migrar_consultas.py
```

As bases de dados da aplicação web e da aplicação CLI/Tkinter podem ser independentes.

---

## ▶️ Executar a aplicação

### Aplicação web — Flask

```powershell
.\.venv\Scripts\python.exe app.py
```

Abrir no navegador:

http://127.0.0.1:5000

Na primeira utilização, configurar a conta inicial conforme o fluxo disponibilizado pela aplicação.

### Aplicação gráfica — Tkinter

```powershell
.\.venv\Scripts\python.exe main_gui.py
```

### Aplicação CLI

```powershell
.\.venv\Scripts\python.exe main.py
```

**Nota:** alguns módulos podem estar disponíveis na CLI ou na aplicação web sem possuírem uma interface gráfica Tkinter própria.

O servidor Flask incluído é destinado ao desenvolvimento e testes locais, não a um ambiente de produção.

---

## 🧪 Testes

O projeto inclui testes automatizados para funcionalidades, autenticação, permissões e componentes da aplicação.

### Executar unittest

```powershell
python -m unittest discover -s tests -p "test_*.py" -q
```

### Executar pytest

```powershell
python -m pytest -q
```

### Resultados da validação final

Na última validação realizada durante o desenvolvimento:

- **117 testes unittest aprovados.**
- **122 testes pytest aprovados.**
- **26 subtests aprovados.**

Estes resultados correspondem à execução no ambiente de desenvolvimento, não a uma garantia de execução automática em qualquer instalação.

---

## 📐 Documentação UML

O projeto inclui diagramas produzidos em Draw.io, disponibilizados em formatos editáveis e de imagem.

### Sessão 7

- [Diagrama de sequência — Autenticação](docs/uml/diagrama_sequencia_auth.png)
- [Diagrama de sequência — Marcação de consulta](docs/uml/diagrama_sequencia_consulta.png)
- [Diagrama de casos de uso](docs/uml/diagrama_caso_uso.png)

### Sessão 8

- [Diagrama de atividades — Autenticação](docs/uml/diagrama_actividade_auth.png)

Os ficheiros `.drawio` correspondentes estão disponíveis na pasta `docs/uml/`.

---

## 👨‍💻 O meu contributo

**Daniel Silva**

Neste projeto académico em equipa, participei no desenvolvimento, integração e validação de componentes do VetAmigos.

Entre os trabalhos em que estive envolvido destacam-se:

- Desenvolvimento e integração de funcionalidades da aplicação web Flask.
- Implementação e melhoria de páginas e interfaces.
- Integração de funcionalidades relacionadas com animais, consultas e respetiva apresentação.
- Trabalho de segurança com autenticação, bcrypt e JWT.
- Desenvolvimento de testes automatizados para autenticação e sessões.
- Elaboração do diagrama de sequência da autenticação.
- Integração e revisão de alterações através de branches e Pull Requests.
- Execução de testes e correção de problemas de integração.
- Consolidação e atualização da documentação do projeto.

O desenvolvimento foi colaborativo, sendo os restantes componentes e funcionalidades resultado do trabalho conjunto da equipa.

---

## 👥 Equipa

Projeto realizado no âmbito do Curso de Python do IEFP.

- **Daniel Silva**
- **David Branco**
- **Alexandre Petarli**
- **Regina Silva**

O histórico de commits preserva os contributos realizados durante o desenvolvimento.

### Repositório académico original

[DanielCardosoSilva/VetAmigos](https://github.com/DanielCardosoSilva/VetAmigos)

### Versão de portefólio

[DanielCardosoSilva/vetamigos-python](https://github.com/DanielCardosoSilva/vetamigos-python)

Esta versão foi criada para apresentar o projeto no meu portefólio pessoal e permitir melhorias futuras de forma independente do repositório académico.

---

## 📌 Estado do projeto

**Projeto académico concluído.**

As funcionalidades previstas para as sessões de desenvolvimento foram implementadas e integradas no repositório principal.

O projeto poderá continuar a receber melhorias, nomeadamente na interface gráfica desktop, experiência de utilização, testes e documentação.

---

## 📚 Contexto académico

Desenvolvido no âmbito do **Curso de Python do IEFP**, incluindo atividades de programação orientada a objetos, bases de dados, interfaces gráficas, desenvolvimento web, segurança e testes.

A aplicação constitui um projeto de aprendizagem e demonstração técnica, não uma solução certificada para utilização em produção.

---

*VetAmigos — Projeto académico de gestão veterinária desenvolvido em Python.*