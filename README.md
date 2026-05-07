Para rodar:
# BusFlow API

API REST construída com FastAPI e persistência em Delta Lake.
Paginação pensada para alta performance.

## Tecnologias

- **FastAPI** — framework web
- **Delta Lake** — persistência de dados
- **Pandas** + **PyArrow** — manipulação de dados
- **Uvicorn** — servidor ASGI
- **uv** — gerenciador de pacotes

## Pré-requisitos

- Python 3.14+
- [uv](https://docs.astral.sh/uv/getting-started/installation/)

## Instalação

```bash
# Clone o repositório
git clone https://github.com/paulogleidson/Projeto_PersistenciaAPI01.git
cd Projeto_PersistenciaAPI01

# Instale as dependências
uv sync
```

## Populando o banco de dados

```bash
uv run python seed.py
```

## Rodando o projeto

```bash
uv run uvicorn main:app --reload
```

A API estará disponível em: `http://127.0.0.1:8000`

Documentação automática: `http://127.0.0.1:8000/docs`


Essas foram as instruções do Professor:
TP1 - TRABALHO PRÁTICO 1
1. Mini Banco de Dados com Delta Lake

Implemente em Python uma classe que gerencie a persistência de uma entidade usando o formato Delta Lake (biblioteca deltalake). A classe deve suportar as operações CRUD completas, respeitando os seguintes requisitos:

Persistência em arquivo Utilize exclusivamente o módulo deltalake para leitura e escrita. Nenhuma operação pode depender de carregar o conjunto completo de dados na memória RAM.

Controle de IDs (autoincremento) Mantenha um arquivo auxiliar com extensão .seq contendo o valor atual do identificador inteiro. A cada nova inserção, o valor deve ser incrementado automaticamente.

Operações obrigatórias
Método	Descrição
insert 	Insere um novo registro
get 	Recupera um registro por ID
list 	Retorna uma página de registros, conforme número e tamanho de página informados
update 	Atualiza um registro existente
delete 	Remove um registro
count 	Retorna o total real de registros armazenados
vacuum 	Compacta e limpa o arquivo de dados, descartando versões antigas, recuperando espaço em disco e mantendo o desempenho a longo prazo

2. Entidade do Domínio

Defina uma entidade com no mínimo 5 atributos, relacionada ao domínio escolhido pelo grupo no TP0. Implemente uma classe Python para representá-la.

    Exemplo (não permitido): Cliente com atributos id, nome, cpf, endereço, email, fone, cidade, uf, cep. Escolha uma entidade diferente de Cliente, inclusive nos atributos.

3. API REST com FastAPI

Implemente uma API REST usando FastAPI com os seguintes endpoints, cada um em uma classe ou módulo dedicado. Valide todas as entradas com Pydantic e evite endpoints que recebam dicionários genéricos.
ID	Funcionalidade
F1 	Inserção: recebe um JSON com os dados da entidade e insere no minibanco.
F2 	Listagem paginada: permite ao cliente definir número e tamanho da página via query string; retorna apenas a página solicitada. Sugestão: use .to_batches(batch_size=page_size) do deltalake.
F3 	CRUD completo seguindo as convenções REST (GET, POST, PUT/PATCH, DELETE). As operações devem agir diretamente no arquivo, sem reescrevê-lo integralmente.
F4 	Contagem: retorna o número atual de registros da entidade.
F5 	Exportação CSV via streaming: transmite todos os registros em formato CSV sem carregar o arquivo inteiro na memória.
F6 	Exportação CSV compactada via streaming: mesmo que F5, mas entregando o arquivo CSV compactado em .zip.
F7 	Hash de dado: recebe um valor e o nome do algoritmo (MD5, SHA-1 ou SHA-256) e retorna o hash correspondente.
4. Script de Carga Inicial

Crie um script Python que popule o minibanco com no mínimo 1.000 registros da entidade escolhida, com dados realistas. Sugestão: utilize a biblioteca Faker com localização pt_BR.
5. Divisão de Tarefas

Crie o arquivo divisao_tarefas.txt descrevendo objetivamente o que cada membro do grupo implementou.
Observações Gerais

    Apresentação presencial e obrigatória. Cada membro dispõe de 5 minutos. A ausência implica nota zero para o ausente. Apresentação remota não será aceita. A nota pode variar entre os membros conforme a participação demonstrada.
    Modularize o código: cada funcionalidade deve estar em uma classe ou módulo específico.
    Entrega: envie apenas o código-fonte e o script de carga, sem os arquivos de dados gerados. Não inclua arquivos ou pastas desnecessários (ex.: .venv, __pycache__, .git, etc.). Inclua o arquivo pyproject.toml com as dependências do projeto.
    Qualidade dos dados: gere dados realistas; valores sem sentido (ex.: "asdfghjkl") serão penalizados.
    Evite o módulo typing legado: não use List, Optional, Dict, etc. Prefira a sintaxe nativa do Python 3.10+ (list, str | None, etc.). O uso de Field do Pydantic é permitido.
    Nunca carregue a tabela inteira: aplique sempre paginação ou filtros ao consultar o banco.
(O trabalho era em equipe mas eu fiz sozinho)
