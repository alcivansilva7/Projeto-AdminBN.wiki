# AdminBN :iphone::desktop_computer:

### Objetivo:

Este repostório foi criado para o projeto de conclusão da disciplina de projeto integrador.
Os arquivos aqui contidos servem para executar o projeto, aqui constam arquivos de
configuração e execução do projeto.

###### Para obter o repositório em sua máquina instale o git e execute o comando:

```shell
git clone https://github.com/alcivansilva7/Projeto-AdminBN.git
```
***
### Como Instalar:
1. Baixe e instale o __Docker Desktop__ para criar as imagens do sistema.  
Link para download: https://www.docker.com/products/docker-desktop/
2. Acesse o diretório __container__ na pasta do projeto que você obteve do __github__, dentro do diretório crie o arquivo __config.env__,  
nele você irá cadastrar os valores das variáveis de ambiente como disposto a seguir:
      * BOT_CHAVE=<Aqui você deve pôr a chave/token que o telegram gera para o seu BOT>
      * HOST_MIKROTIK=<Aqui você deve pôr o IP do seu MIKROTIK para que possa ser executado os comandos>
      * USER_MIKROTIK=<Aqui você deve pôr o usuário do seu MIKROTIK para que o __AdminBN__ possa acessar via __SSH__>
      * PASSWORD_MIKROTIK=<Aqui você deve pôr a senha do seu MIKROTIK para que o __AdminBN__ possa acessar via __SSH__>
      * PORT_SSH=<Aqui você deve pôr a porta __SSH__ do seu MIKROTIK para que o __AdminBN__ possa acessar o equipamento e executar os comandos>
3. 