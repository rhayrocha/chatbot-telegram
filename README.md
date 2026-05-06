# Telegram Weather Chatbot (n8n)

Este projeto consiste em um chatbot para o Telegram desenvolvido de forma 100% visual (No-Code/Low-Code) através do **n8n**.

O bot recebe o nome de uma cidade enviada pelo usuário, consulta a API da OpenWeather para buscar o clima atual em tempo real e retorna uma mensagem amigável com a temperatura em graus Celsius. O ambiente foi testado e validado em uma infraestrutura conteinerizada rodando n8n no modo *Queue* (Fila) com Redis e PostgreSQL.

## Funcionalidades e Fluxo (Workflow)

1. **Gatilho (Trigger):** O bot escuta mensagens de texto via Telegram de forma contínua (através de Webhook).
2. **Tratamento de Dados (Code Node):** O texto enviado pelo usuário é normalizado (remoção de acentos, espaços em branco extras e conversão para letras minúsculas) utilizando JavaScript para garantir a precisão da busca.
3. **Integração de API:** Consome a API gratuita da OpenWeather passando os parâmetros de busca, idioma (`pt\_br`) e unidade de medida (`metric`).
4. **Tratamento de Erros (If Node):** O fluxo verifica o código HTTP (Status `200`).

   * **Sucesso:** Retorna a temperatura exata arredondada (Ex: *"🌤️ A temperatura em Rio de Janeiro é de 25°C."*).
   * **Falha/Fallback:** Caso a cidade não seja encontrada, o bot orienta o usuário com uma mensagem de erro amigável (Ex: *"❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR)."*).

\---

## Como importar o Workflow no n8n

1. Faça o download do arquivo `workflow-chatbot-telegram.json` presente neste repositório.
2. Abra o seu ambiente n8n.
3. No canto superior direito da tela de Workflows, clique em **Import from File...** (ou use o atalho `Ctrl+O` / `Cmd+O`).
4. Selecione o arquivo `.json` baixado.

\---

## Configurando as Credenciais

Para que o workflow funcione corretamente, é necessário configurar duas chaves de API. **Nenhuma credencial ou token está salvo neste repositório por questões de segurança.**

As variáveis esperadas pelo projeto são:

* `TELEGRAM\_BOT\_TOKEN`: Obtido criando um bot através do [@BotFather](https://t.me/botfather) no Telegram.
* `OPENWEATHER\_API\_KEY`: Obtido criando uma conta de desenvolvedor na [OpenWeather](https://home.openweathermap.org/).

**Como inserir no seu n8n:**

1. **Telegram:** No nó "Telegram Trigger" e nos nós finais de "Send a text message", clique em *Credentials*, crie uma nova credencial nativa do Telegram e cole o seu `TELEGRAM\_BOT\_TOKEN`.
2. **OpenWeather:** O fluxo foi construído seguindo boas práticas de DevOps, puxando a chave diretamente das variáveis de ambiente do sistema. Certifique-se de declarar a variável `OPENWEATHER\_API\_KEY` no seu `.env` ou no seu arquivo `docker-compose.yml` e reinicie o seu container.

\---

## Como testar e executar o Chatbot

Após importar o workflow e configurar as variáveis:

1. No n8n, ative o fluxo mudando a chave no canto superior direito para **Active**. *(Se estiver rodando localmente, certifique-se de que configurou um túnel HTTPS seguro, como o Ngrok, na variável `WEBHOOK\_URL` do n8n).*
2. Abra o seu bot no Telegram.
3. **Teste de Sucesso:** Envie o nome de uma cidade, ex: `Rio de Janeiro`.

   * **Retorno esperado:** *"🌤️ A temperatura em Rio de Janeiro é de 25°C."*
4. **Teste de Falha:** Envie uma cidade inexistente ou texto aleatório, ex: `Narnia`.

   * **Retorno esperado:** *"❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR)."*

\---

*Projeto desenvolvido para fins de estudo e consolidação de habilidades em automação e integração de APIs.*

