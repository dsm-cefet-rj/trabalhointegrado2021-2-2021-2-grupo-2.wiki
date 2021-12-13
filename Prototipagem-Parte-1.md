### CEFET/RJ - PROGRAMAÇÃO SOFTWARE WEB - DIOGO SILVEIRA MENDONÇA
### TRABALHO EM GRUPO - PROTOTIPAGEM
### NOMES: ANDRESSA DOS SANTOS, DAYVISON AUGUSTO DE OLIVEIRA DA COSTA, JOSÉ PAULO MACEDO, NICOLAS VYCAS NERY.

# DJAN

**Nome/Propósito:** Interagir com outros usuários através da troca de mensagens.

**Business Case:** Uma rede social, que apresenta o diferencial da plataforma ser personalizável de acordo com as preferências do usuário. Para aumentar o tempo de permanência na plataforma, as mensagens postadas serão apagadas após 24 horas, o que gera o interesse no usuário para não perder as postagens de outros usuários.
As mensagens recebidas serão exibidas na tela principal do usuário (feed) na formatação da mais recente para as mais antigas, de acordo com a configuração gerada por quem enviou a mensagem.
Para gerar valor, a plataforma contará com anúncios providos pelo AdMob. Estes anúncios serão dispostos no decorrer do feed.

**Processo de Negócio Principal:** Primeiramente a pessoa realiza o seu cadastro nesta rede social, colocando o seu nome de usuário e a sua senha. Após este processo, esta pessoa é livre para personalizar a interface,assim como o próprio perfil, das mais variadas formas que o sistema permite. Ela pode começar a seguir outras pessoas para que  esta comece a receber postagens destes outros usuários e esta mesma pode começar a postar algo para que apareça aos outros usuários.

**Entidades:** Mensagem (José Paulo), Configuração (Dayvison), Feed (Nicolas), Perfil de usuário(Andressa).

#### Casos de uso:
* O usuário pode se criar uma nova conta através de criação de conta.
* O usuário pode se autenticar através da tela de login.
* O usuário através do menu hambúrguer no feed, pode fazer o logout.
* O usuário através do menu hambúrguer no feed, pode acessar a página "Quem estou seguindo".
* O usuário na tela "Buscar usuário" pode buscar um usuário.
* O usuário em um Perfil de outro usuário pode "seguir" ou "deixar de seguir" um usuário.
* O usuário em um Perfil de outro usuário pode denunciar "seguir" um usuário.
* O usuário na tela "Quem estou seguindo" pode listar todos os usuários do qual ele segue.
* O usuário na tela "Quem estou seguindo" pode encontrar o perfil de um usuário que ele segue. 
* O usuário na tela "Quem estou seguindo" pode ir para a tela "Buscar usuário".
* O usuário pode visualizar as últimas mensagens dos outros usuários através da tela principal "feed".
* O usuário terá a opção de voltar a uma tela anterior com o botão voltar ou cancelar em qualquer tela com exceção do "feed".
* O usuário através do menu hambúrguer no feed, pode acessar a página de configurações.
* O usuário pode enviar uma nova mensagem através da tela de nova mensagem. 
* O usuário pode editar a mensagem enviada uma vez, através do menu, no botão editar.
* O usuário pode através da tela de edição de mensagem pode excluir a mensagem.
* O usuário pode comentar as mensagens recebidas em seu feed, caso o usuário tenha permitido.
* O usuário pode classificar as mensagens na tela de comentários com o botão de "like" ou "dislike"
* O usuário pode denunciar as mensagens de acordo com as diretrizes da plataforma
* O usuário pode editar o nome de perfil, através do campo de texto "Editar Nome", em configurações.
* O usuário através do menu hambúrguer no feed, pode acessar a página "meu perfil".
* O usuário pode criar uma propaganda.
* O usuário pode criar um grupo.
* O usuário pode criar uma enquete dentro do grupo.
* O usuário pode adicionar membros no grupo.
* O moderador e o administrador pode excluir um grupo.
* O usuário pode criar uma mensagem no grupo.
* O administrador pode excluir usuários da plataforma através de uma denuncia.
* O administrador pode ignorar uma denuncia.
* O administrador receberá uma mensagem solicitando análise das denúncias após 15 solicitações em cima da mesma publicação.
* O administrador pode bloquear os usuários da plataforma temporariamente, com base nas diretrizes da mesma.

#### Mini Mundo

O sistema possuirá um interface mobile first na cor personalizada pelo usuário com bordas também personalizadas pelo usuário.
O usuário entra com um login e senha, a senha será armazenada hasheada com o algoritmo sha-256, ele pode enviar uma mensagem que será transmitida a todos os outro usuário que estão configurados a receber a mensagem.
As páginas da qual o usuário tem acesso são um feed onde ele receberá todas as mensagens transmitidas dos outros usuários do qual ele está configurado a receber as mensagens na ordem de mais recente para mais antiga, acesso a perfis do usuário onde ele pode ver as últimas mensagens de um determinado usuário, e uma página de configuração onde poderá se gerencia opções da conta e usuários do qual ele vai receber as últimas mensagens. as outras páginas que o usuário pode acessar estarão disponíveis em um menu hamburger no canto superior esquerdo.
As configurações do usuário serão a aparência da interface, cores e bordas, e aparência de suas mensagens, cores do texto e opções de apresentação das imagens.
As mensagens contêm um o nome do usuário  que a produziu com o link para o seu perfil, serão voláteis e terão duração de 1 dia, poderão conter 1 imagem e um texto de no máximo 512 caracteres.
Tela inicial para cadastro de usuário ou logar como usuário já existente, através de login e senha.
