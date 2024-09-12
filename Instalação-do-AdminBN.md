### Como Instalar:
1. Baixe e instale o __Docker Desktop__ para criar as imagens do sistema.  
Link para download: https://www.docker.com/products/docker-desktop/
2. Acesse o telegram e na barra de pesquisa procure por __@BotFather__ lá você deverá criar o seu BOT e o telegram irá gerar um __TOKEN__ de acesso para que o BOT possa funcionar.
3. Acesse o diretório __container__ na pasta do projeto que você obteve do __github__, dentro do diretório crie o arquivo __config.env__, nele você irá cadastrar os valores das variáveis de ambiente como disposto a seguir:
      * BOT_CHAVE=<Aqui você deve pôr a chave/token que o telegram gera para o seu BOT>
      * HOST_MIKROTIK=<Aqui você deve pôr o IP do seu MIKROTIK para que possa ser executado os comandos>
      * USER_MIKROTIK=<Aqui você deve pôr o usuário do seu MIKROTIK para que o __AdminBN__ possa acessar via __SSH__>
      * PASSWORD_MIKROTIK=<Aqui você deve pôr a senha do seu MIKROTIK para que o __AdminBN__ possa acessar via __SSH__>
      * PORT_SSH=<Aqui você deve pôr a porta __SSH__ do seu MIKROTIK para que o __AdminBN__ possa acessar o equipamento e executar os comandos>
4. Abra o __Docker Desktop__ no seu computador e deixe o __Docker Engine__(motor do docker) iniciar.
5. Após o __Docker Desktop__ ser iniciado abra o __prompt de comando ou o terminal__, navegue até o diretório do projeto que foi clonado do __github__ e acesse a pasta container.
6. Dentro da pasta container execute o comando ```docker compose up -d```, esse comando irá criar as imagens docker do __BOT e do Servidor__ já com suas dependências instaladas.
7. Feito o passo anterior você poderá acessar o seu bot via telegram, ele irá solicitar um usuário e senha, por padrão o usuário cadastrado é o __administrador__ e a senha padrão é de __123456__.
> [!CAUTION]
No seu primeiro uso o Administrador da rede deverá alterar a senha padrão do usuário __administrador__ afim de garantir a segurança da sua rede, __ele jamais deverá manter a senha de administrador como padrão!__

## Conclusão
O desenvolvimento do bot Telegram para administração de serviços de rede atingiu os resultados esperados, fornecendo uma solução inovadora, acessível e funcional. O projeto permitiu a criação de uma interface amigável e eficiente para o gerenciamento remoto de redes, demonstrando a viabilidade de integrar serviços essenciais como DHCP e Hotspot com uma plataforma de mensagens amplamente utilizada, como o Telegram. A metodologia de desenvolvimento baseada em sprints foi crucial para organizar o progresso e ajustar as funcionalidades de acordo com o feedback contínuo. A solução final apresentou um desempenho satisfatório em termos de usabilidade, economia de recursos e segurança, sendo bem recebida pelos usuários que participaram dos testes.
Dentre os desafios enfrentados, destacam-se a integração com múltiplos serviços de rede e a implementação de mecanismos de segurança para garantir o uso autorizado do bot. No entanto, esses obstáculos foram superados com sucesso, resultando em um sistema confiável e de fácil manutenção. O projeto também cumpre um papel importante na democratização do acesso a ferramentas de administração de redes, uma vez que possibilita que redes de pequeno
porte ou com recursos limitados implementem soluções eficientes sem a necessidade de grandes investimentos.

## Dúvidas?
Em caso de duvidas entre em contato através dos E-mails: [alcivansilva7@gmail.com](mailto:alcivansilva7@gmail.com) ou [mizael.a@escolar.ifrn.edu.br](mailto:mizael.a@escolar.ifrn.edu.br)