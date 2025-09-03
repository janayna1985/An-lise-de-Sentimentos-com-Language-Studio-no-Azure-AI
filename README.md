# An-lise-de-Sentimentos-com-Language-Studio-no-Azure-AI
Análise de texto e sentimento com Language Studio no Azure

Análise de Sentimento com Azure Language Studio
📌 Descrição do Projeto

Este projeto tem como objetivo analisar avaliações de clientes a respeito de suas experiências com um serviço/produto, utilizando o Azure Language Studio.
A partir dos comentários fornecidos, a ferramenta é capaz de identificar se a experiência foi positiva, negativa ou neutra, auxiliando empresas a entenderem melhor a percepção dos clientes e a tomarem decisões baseadas em dados.

🧰 Tecnologias Utilizadas

Azure Cognitive Services

Language Studio (Análise de Texto e Sentimento)

GitHub para versionamento e entrega do projeto

🎯 Objetivo da Análise

Extrair insights de avaliações reais ou simuladas de clientes

Identificar a polaridade do sentimento:

Positivo → quando o cliente demonstra satisfação

Negativo → quando o cliente relata problemas ou frustrações

Neutro → quando o cliente é imparcial ou descreve fatos sem emoção

🔎 Como Funciona

Os comentários dos clientes foram inseridos no Language Studio.

O serviço processou o texto e classificou automaticamente o sentimento.

Foram gerados resultados que indicam:

Polaridade principal (Positivo, Negativo, Neutro)

Pontuação de confiança (probabilidade associada a cada classe)


📝 Passo a Passo para Reproduzir
1. Criar uma conta no Azure

Acesse portal.azure.com

Crie uma conta gratuita (a Microsoft oferece créditos iniciais para novos usuários).

2. Criar um recurso de Language Service

No portal do Azure, clique em Criar um recurso.

Pesquise por Language Service.

Configure o recurso com as opções básicas (nome, região, grupo de recursos).

Após a criação, copie a Chave de Acesso e o Endpoint.

3. Acessar o Language Studio

Vá para Language Studio
.

Faça login com sua conta Azure.

Conecte seu recurso criado na etapa anterior.

4. Criar um projeto de Análise de Sentimento

Clique em Create new project.

Escolha a opção Analyze Sentiment and Opinions.

Insira textos ou carregue um arquivo contendo as avaliações dos clientes.

5. Executar a análise

Clique em Run para processar os textos.

O Language Studio exibirá os resultados com a classificação (Positivo, Negativo, Neutro) e as pontuações de confiança.

6. Exportar resultados (opcional)

Você pode exportar os resultados em JSON ou CSV.

Inclua os arquivos gerados no repositório, se necessário.

🚀 Possíveis Aplicações

Monitoramento de satisfação de clientes

Apoio na tomada de decisão empresarial

Identificação de pontos de melhoria em serviços e produtos

📂 Estrutura do Repositório

📁 projeto-analise-sentimento
 
 ├── 📄 README.md        # Documentação do projeto
 
 ├── 📄 exemplos.json    # Exemplos de saída do Language Studio
 
 └── 📄 dados.csv        # Base de avaliações utilizada (se aplicável)

✅ Conclusão

A análise de sentimentos com o Azure Language Studio mostrou-se uma solução prática e eficiente para compreender como os clientes percebem suas experiências. Essa abordagem pode ser expandida para cenários de monitoramento em tempo real, chatbots inteligentes e análise de redes sociais.
