# Resumo

Informações relevantes para os participantes de um grupo de mensagens podem estar
distribuídas entre publicações e arquivos compartilhados em momentos diferentes. Diante
disso, este Projeto de Graduação tem como objetivo o desenvolvimento de um chatbot
baseado em IA, integrado à plataforma Telegram, para facilitar o acesso e a recuperação de
informações compartilhadas em grupos de mensagens. A solução consiste em um sistema
que reúne, armazena e processa informações, permitindo que os membros do grupo façam
perguntas ao sistema, e o mesmo responde com base no conteúdo já publicado anteriormente
no grupo. Diante do exposto, utiliza-se uma arquitetura envolvendo diferentes tecnologias
e serviços. tais como o Telegram que atua como a interface de interação para os usuários,
o n8n empregado na automação e orquestração dos fluxos de trabalho, o PostgreSQL
utilizado para o armazenamento estruturado de informações, o Pinecone para a indexação e
recuperação de representações vetoriais dos conteúdos, e o modelo da OpenAI para a geração
de embeddings e elaboração das respostas. O projeto também inclui controle de acesso, que
limita o uso do chatbot a grupos previamente autorizados e garante que as respostas sejam
enviadas apenas mediante iniciação explícita do usuário. O desenvolvimento do mesmo têm
quatro pilares centrais: desenho da arquitetura, integração de tecnologia, implementação
funcional da aplicação e testes, nesse último, questões relacionadas à comunicação do
serviço, configuração das APIs e integração com o tratamento e a persistência de dados e
à automação dos fluxos de processamento são abordados para garantir que os diferentes
componentes funcionem. Dessa forma, o trabalho busca demonstrar a aplicação integrada
de tecnologias, automação e armazenamento de dados na construção de um sistema
conversacional voltado à consulta de informações no Telegram.
