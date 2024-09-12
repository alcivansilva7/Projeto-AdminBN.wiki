### Como Instalar:
1. Baixe e instale o __Docker Desktop__ para criar as imagens do sistema.  
Link para download: https://www.docker.com/products/docker-desktop/
2. Acesse o telegram e na barra de pesquisa procure por __@BotFather__ lá você deverá criar o seu BOT e o telegram irá gerar um __TOKEN__ de acesso para que o BOT possa funcionar.
3. Acesse o diretório __container__ na pasta do projeto que você obteve do __github__, dentro do diretório crie o arquivo __config.env__,  
nele você irá cadastrar os valores das variáveis de ambiente como disposto a seguir:
      * BOT_CHAVE=<Aqui você deve pôr a chave/token que o telegram gera para o seu BOT>
      * HOST_MIKROTIK=<Aqui você deve pôr o IP do seu MIKROTIK para que possa ser executado os comandos>
      * USER_MIKROTIK=<Aqui você deve pôr o usuário do seu MIKROTIK para que o __AdminBN__ possa acessar via __SSH__>
      * PASSWORD_MIKROTIK=<Aqui você deve pôr a senha do seu MIKROTIK para que o __AdminBN__ possa acessar via __SSH__>
      * PORT_SSH=<Aqui você deve pôr a porta __SSH__ do seu MIKROTIK para que o __AdminBN__ possa acessar o equipamento e executar os comandos>
3. 