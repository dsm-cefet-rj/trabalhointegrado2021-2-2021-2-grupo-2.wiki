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
1. Criar novo Usuário
2. Login
3. Buscar Usuários 
4. Seguir Usuário
5. Deixar de seguir usuário
6. Criar Mensagem
7. Editar Mensagem
8. Excluir Mensagem
9. Carregar Feed
10. Ver Feed
11. Atualizar Feed
12. Descarregar Feed
13. Ver detalhes Mensagem
15. Criar Like ou Dislike
16. Remover Like ou Dislike 
17. Alterar Like ou Dislike 
18. Comentar mensagem
19. Ver Configurações
20. Alterar Configurações
21. Excluir Conta
22. Denunciar mensagem
23. Banir usuário
24. Ignorar Denuncia 

#### Mini Mundo

O sistema possuirá um interface mobile first na cor personalizada pelo usuário com bordas também personalizadas pelo usuário.
O usuário entra com um login e senha, a senha será armazenada hasheada com o algoritmo sha-256, ele pode enviar uma mensagem que será transmitida a todos os outro usuário que estão configurados a receber a mensagem.
As páginas da qual o usuário tem acesso são um feed onde ele receberá todas as mensagens transmitidas dos outros usuários do qual ele está configurado a receber as mensagens na ordem de mais recente para mais antiga, acesso a perfis do usuário onde ele pode ver as últimas mensagens de um determinado usuário, e uma página de configuração onde poderá se gerencia opções da conta e usuários do qual ele vai receber as últimas mensagens. as outras páginas que o usuário pode acessar estarão disponíveis em um menu hamburger no canto superior esquerdo.
As configurações do usuário serão a aparência da interface, cores e bordas, e aparência de suas mensagens, cores do texto e opções de apresentação das imagens.
As mensagens contêm um o nome do usuário  que a produziu com o link para o seu perfil, serão voláteis e terão duração de 1 dia, poderão conter 1 imagem e um texto de no máximo 512 caracteres.
Tela inicial para cadastro de usuário ou logar como usuário já existente, através de login e senha.
