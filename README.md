# Web Scraper

Script em Python para coletar e estruturar dados de páginas web, utilizando Requests e BeautifulSoup.

## Sobre

Este projeto permite realizar requisições HTTP e extrair informações específicas de páginas HTML. Os dados podem ser processados e organizados para uso em outros projetos ou exportados em formatos estruturados.

## Tecnologias

- Python
- Requests
- BeautifulSoup

## Pré-requisitos

- Python 3 instalado
- pip

## Instalação

Clone o repositório:

```bash
git clone https://github.com/ruzzajv/web-scraper-.git
cd web-scraper-
```

Crie um ambiente virtual:

```bash
python -m venv venv
```

Ative o ambiente virtual:

### Windows

```bash
venv\Scripts\activate
```

### Linux ou macOS

```bash
source venv/bin/activate
```

Instale as dependências:

```bash
pip install requests beautifulsoup4
```

## Uso

Execute o script principal:

```bash
python main.py
```

Adapte o código às páginas que deseja analisar e às informações que pretende coletar.

## Dependências

O projeto utiliza:

- `requests` para realizar requisições HTTP
- `beautifulsoup4` para analisar e navegar pelo HTML

As dependências também podem ser instaladas com:

```bash
pip install -r requirements.txt
```

Exemplo de `requirements.txt`:

```text
requests
beautifulsoup4
```

## Boas práticas

- Verifique se o site permite coleta automatizada
- Consulte os termos de uso e o arquivo `robots.txt`
- Adicione intervalos entre as requisições
- Configure um timeout nas requisições
- Evite sobrecarregar servidores externos

## Autor

[ruzzajv](https://github.com/ruzzajv)
