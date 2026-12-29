# Gerador de Imagens com Inteligência Artificial

## Descrição

Este projeto foi desenvolvido em Python com o objetivo de gerar imagens por meio de Inteligência Artificial a partir de descrições fornecidas pelo usuário. A aplicação solicita o nome do usuário e um prompt descrevendo a imagem desejada, realiza a comunicação com a API de geração de imagens e salva automaticamente o resultado em uma pasta específica do projeto.

Além da geração de imagens, o sistema registra um histórico das operações realizadas, armazenando informações como data, hora, usuário, descrição utilizada e local do arquivo gerado. Também foram implementados mecanismos de tratamento de erros para garantir maior estabilidade e confiabilidade durante a execução.

## Funcionalidades

- Geração de imagens utilizando Inteligência Artificial.
- Entrada personalizada do nome do usuário.
- Criação automática da pasta de armazenamento das imagens.
- Salvamento das imagens com o nome do usuário.
- Registro de histórico das gerações realizadas.
- Tratamento de erros de conexão, timeout e falhas inesperadas.
- Interface simples executada via terminal.

## Tecnologias utilizadas

- Python 3
- Requests
- Pollinations AI
- Manipulação de arquivos com Python
- Tratamento de exceções

## Como executar

```bash
python -m venv venv
# Windows: venv\Scripts\activate | Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
python app.py
```

## Estrutura do projeto

```text
.
├── app.py
├── requirements.txt
├── historico.txt
└── imagens/
    ├── usuario1.png
    └── usuario2.png
```

## Objetivo acadêmico

Este projeto foi desenvolvido como atividade prática da disciplina de Programação em Python, com o objetivo de aplicar conceitos de consumo de APIs, manipulação de arquivos, tratamento de exceções, organização de código e integração com serviços de Inteligência Artificial.

## Agradecimentos

Agradeço ao Prof. Denilson Bernado pela proposta da atividade, que proporcionou a aplicação prática dos conhecimentos de Python e Inteligência Artificial, contribuindo para o desenvolvimento de habilidades em programação e integração de tecnologias modernas.
