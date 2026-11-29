<div align="center">

# 🤖 Engenharia de Prompt e Aplicação em IA

**Um chatbot de terminal com memória de conversa, feito com Python, LangChain e o modelo Llama 3.3 (via Groq).**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-Llama%203.3%2070B-F55036?style=for-the-badge)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green?style=for-the-badge)

</div>

---

## 🎯 Sobre o projeto

Projeto da disciplina de **Engenharia de Prompt e Aplicações em IA**. O **Minha_IA** é um chatbot que roda no terminal e mostra, na prática, três ideias centrais:

- **Prompt de sistema:** define quem é a IA e quais referências ela pode usar.
- **Histórico de mensagens:** cada pergunta e resposta volta para o modelo, e assim ele lembra do que já foi dito.
- **Cadeia (chain) do LangChain:** o template do prompt é encadeado ao modelo (`template | chat`).

## 📂 Arquivos

| Arquivo | Para que serve |
| --- | --- |
| `meu primeiro chat bot` | O chatbot **Minha_IA** (código Python) |
| `biblioteca para langchain para o chatbot` | Comandos `pip install` das bibliotecas |

## 🛠️ Guia para iniciantes

Se você nunca usou Python ou APIs de IA, siga os passos abaixo.

### 1. Pegue sua chave de API 🔑

1. Acesse o [Groq Cloud Console](https://console.groq.com/keys).
2. Crie uma conta gratuita.
3. Clique em **Create API Key**.
4. Copie a chave e guarde em local seguro: ela não aparece de novo.

### 2. Instale as bibliotecas

```bash
pip install langchain langchain-core langchain-groq
```

### 3. Configure a chave

No código, troque `'sua chave aqui'` pela sua chave, **ou melhor**, deixe a chave em uma variável de ambiente para não correr o risco de enviá-la ao GitHub:

```bash
# Windows (PowerShell)
$env:GROQ_API_KEY = "sua-chave"

# macOS / Linux
export GROQ_API_KEY="sua-chave"
```

> ⚠️ **Nunca publique sua chave de API.** Se ela vazar, apague e crie outra no console da Groq.

### 4. Execute

```bash
python "meu primeiro chat bot"
```

Converse normalmente. Para encerrar, digite **`x`**.

```text
--- Minha_IA Ativa ---
Usuário: O que é um ambiente virtual em Python?
Bot: ...
Usuário: x
```

## ⚙️ Como funciona por dentro

```python
chat = ChatGroq(model='llama-3.3-70b-versatile', temperature=0.5)

template = ChatPromptTemplate.from_messages(comando_sistema + historico)
chain = template | chat
resposta = chain.invoke({}).content
```

- `temperature=0.5` equilibra respostas objetivas e naturais.
- `referencias_python` entra no prompt de sistema com links úteis (documentação oficial, guia para iniciantes e PyPI).
- Em caso de erro na chamada à API, o programa mostra a mensagem e encerra.

## 🚀 Ideias para evoluir

- Ler as referências de arquivos ou da web (RAG)
- Salvar o histórico em arquivo
- Trocar o terminal por uma interface web

## 📄 Licença

Distribuído sob a licença **MIT**. Veja o arquivo [`LICENSE`](LICENSE).

---

<div align="center">

Feito por **[Rodrigo Nunes dos Santos](https://github.com/rodrigocode2)** · Ciência da Computação · UDF

</div>
