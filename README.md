<div align="center">

# Cypher AI

**Assistente de IA modular para navegador**

![Backend: Python / Flask](https://img.shields.io/badge/Backend-Python%20%2F%20Flask-1B4675?style=flat-square&labelColor=161B22) ![Integrações: Ollama · Gemini · Groq](https://img.shields.io/badge/Integra%C3%A7%C3%B5es-Ollama%20%C2%B7%20Gemini%20%C2%B7%20Groq-1B4675?style=flat-square&labelColor=161B22) ![Status: Experimental](https://img.shields.io/badge/Status-Experimental-1B4675?style=flat-square&labelColor=161B22)

[Interface](site) · [Dependências](requirements.txt)

</div>

---

Cypher AI é um projeto de estudo de integração entre modelos de IA e aplicações web. A interface permite conversar com provedores locais ou via API.

## Funcionalidades

- Chat no navegador com seleção de provedores.
- Modos Ollama local, Gemini e Groq.
- Backend Flask e frontend HTML, CSS e JavaScript.
- Configuração de chaves por variáveis de ambiente.
- Comandos especiais para respostas rápidas.

## Arquitetura

```mermaid
flowchart LR
  U[Navegador] --> B[Flask /chat]
  B --> O[Ollama local]
  B --> G[Gemini API]
  B --> Q[Groq API]
```

## Instalação local

Na raiz do projeto:

```bash
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
python -m pip install -r requirements.txt
```

Copie `.env.example` para `.env` e configure os provedores desejados. As variáveis incluem `GROQ_API_KEY`, `GEMINI_API_KEY` e `OLLAMA_MODEL`. O modo local depende de um Ollama em execução com o modelo instalado; os modos remotos exigem credenciais próprias. Nunca publique seu `.env`.

```bash
python cypher_ai..py
```

O servidor Flask utiliza a porta 5000; [http://localhost:5000](http://localhost:5000) retorna o status da API. Abra a interface do diretório `site/` em outro terminal com `python -m http.server 8000 --directory site` e acesse [http://localhost:8000](http://localhost:8000). O nome do arquivo acima contém dois pontos antes da extensão, conforme o código atual.

## Checklist de validação manual

Com o Flask em execução e a interface aberta:

- [ ] Consultar `GET /` e verificar se a API responde.
- [ ] Enviar uma mensagem vazia e conferir a mensagem de validação.
- [ ] Enviar uma mensagem em um provedor configurado e conferir se a resposta aparece no chat.
- [ ] Testar um provedor indisponível e observar a resposta de erro.
- [ ] Confirmar que as credenciais permanecem nas variáveis de ambiente do backend.

Roteiro sugerido para regressão; ainda precisa ser executado em cada ambiente. Provedores remotos podem consumir créditos.

## Estrutura

| Caminho | Função |
|---|---|
| [cypher_ai..py](cypher_ai..py) | Servidor Flask e integração |
| [gemini_service.py](gemini_service.py) | Serviço Gemini |
| [groq_service.py](groq_service.py) | Serviço Groq |
| [ollama_service.py](ollama_service.py) | Serviço Ollama |
| [site/](site/) | Interface web |
| [requirements.txt](requirements.txt) | Dependências |
| [README.txt](README.txt) | Documentação original preservada |

Projeto experimental de aprendizagem. A disponibilidade depende dos serviços e do ambiente de execução; o modo de desenvolvimento não se destina à publicação em produção.
