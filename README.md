Bot do Clima no Telegram com n8n
Este projeto consiste em um chatbot integrado ao Telegram que utiliza a plataforma de automação n8n para consultar e retornar a temperatura atual de qualquer cidade informada pelo usuário. O desafio foi desenvolvido seguindo critérios rigorosos de portabilidade, boas práticas de segurança e tratamento de exceções.

Tecnologias Utilizadas
n8n (v1.122.4): Plataforma de automação executada localmente via Docker em modo avançado de filas (Queue Mode).

PostgreSQL: Base de dados para persistência das execuções do n8n.

Redis: Gestor de filas responsável por intermediar a comunicação na stack do n8n.

ngrok: Túnel seguro para exposição do webhook local para o Telegram.

OpenWeather API: Serviço de meteorologia utilizado para consultar o clima em tempo real.

Telegram Bot API: Interface do chatbot para interação com o usuário final.

Variáveis Globais de Ambiente Esperadas
Para garantir a segurança e a portabilidade do projeto (sem tokens reais hardcoded no repositório), o workflow utiliza estritamente as seguintes variáveis de ambiente injetadas no n8n:

OPENWEATHER_API_KEY: Chave de acesso para a API do OpenWeatherMap.

TELEGRAM_BOT_TOKEN: Token de autenticação gerado pelo BotFather para o chatbot.

Como Rodar o Projeto (Passo a Passo)
1. Clonar o Repositório
No terminal da sua máquina, clone este repositório e acesse a pasta do projeto:

git clone https://github.com/Guigoun/chatbot-telegram.git
cd SEU_REPOSITORIO

2. Inserir as Credenciais no Ambiente Docker
A infraestrutura está descrita no arquivo opcional docker-compose.yml. Abra este arquivo e localize as seções "environment:" presentes nos serviços n8n-editor e n8n-worker. Substitua os valores fictícios pelos seus tokens reais:

environment:

OPENWEATHER_API_KEY=sua_chave_real_da_openweather

TELEGRAM_BOT_TOKEN=seu_token_real_do_bot_telegram

3. Iniciar os Containers
Na raiz do projeto (onde está o arquivo docker-compose.yml), execute o comando abaixo para iniciar todos os serviços em segundo plano:

docker compose up -d

4. Importar o Fluxo no n8n
Acesse o painel do n8n editor pelo seu navegador através de: http://localhost:5678.

No canto superior direito da área de trabalho do fluxo, clique no menu de três pontinhos (...).

Escolha a opção Import from File....

Selecione o arquivo workflow-chatbot-telegram.json contido neste repositório.

Altere a chave do fluxo no canto superior direito para Active (Ativo).

Integração Opcional: Google Gemini (Melhoria de Saída)
Conforme os requisitos opcionais do desafio, o workflow está preparado para receber inteligência artificial generativa:

Onde o nó foi colocado: O nó do Google Gemini foi posicionado logo após a ramificação de sucesso (True) do nó condicional IF. Ele recebe o JSON de clima limpo gerado pelo OpenWeather para reescrever a mensagem final de forma natural e amigável antes do envio ao usuário.

Como ativá-lo com as credenciais no n8n:

No n8n, clique na engrenagem de Credentials no menu lateral esquerdo.

Clique em Add Credential e pesquise por Google Gemini ou Google AI.

Insira a sua API Key obtida no painel do Google AI Studio.

Abra o nó do Gemini dentro do workflow e associe essa credencial recém-criada ao campo correspondente.

Mecanismo de Fallback: Caso o avaliador não possua ou não insira credenciais do Gemini, o workflow executará automaticamente um nó de fallback estruturado via código/expressão fixa, garantindo a resposta funcional e amigável sem custos adicionais de infraestrutura.

O que esperar de retorno (Como Testar)
Abra o chat com o seu Bot ativo no Telegram e envie mensagens utilizando os seguintes cenários de teste cobertos pela avaliação:

Cidade Válida (Sem UF)
Envio: Curitiba
Retorno Esperado: O bot retornará o nome oficial da cidade acompanhado de sua temperatura atual convertida e arredondada em graus Celsius.
Exemplo: A temperatura em Curitiba é de 22°C

Cidade Válida (Com formato Cidade,UF)
Envio: São Paulo, SP ou Curitiba,PR
Retorno Esperado: O nó de formatação (Edit Fields) isola o nome limpo da cidade principal (são paulo) para evitar quebras de busca globais na API. O bot responde com sucesso.
Exemplo: A temperatura em São Paulo é de 24°C

Teste de Tratamento de Erros (Cidade Inexistente)
Envio: Grifinória
Retorno Esperado: O nó HTTP capturará a falha 404 sem derrubar o fluxo. O nó condicional guiará a execução para a rota falsa de erro, respondendo exatamente com a string obrigatória exigida:
Exemplo: Cidade não encontrada. Use o formato Cidade,UF (ex.: São Paulo,SP).

Desenvolvido por Guilherme Licati.
