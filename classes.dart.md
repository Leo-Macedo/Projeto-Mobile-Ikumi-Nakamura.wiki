# classes.dart
## Jogo
``` dart
class Jogo {
  final String nome;
  final String img;
  final String descricao;
  final int ano;
  final String participacao;

  Jogo({
    required this.nome,
    required this.img,
    required this.descricao,
    required this.ano,
    required this.participacao,
  });
}
```
<br>
A classe Jogo armazena informações sobre um jogo, como nome, imagem, descrição, ano de lançamento e a participação do artista ou empresa. Esses dados são importantes para exibir detalhes sobre os jogos nos quais a artista envolvida, permitindo que o aplicativo mostre o impacto e a contribuição de cada jogo no contexto da carreira da artista.


## Artista
``` dart
class Artista {
  final String nome;
  final String nascimento;
  final String img;
  final String descricao;
  final String titulo;
  final String img2;
  final String descricao2;
  final String titulo2;

  Artista({
    required this.nome,
    required this.img,
    required this.descricao,
    required this.titulo,
    required this.img2,
    required this.descricao2,
    required this.titulo2,
    required this.nascimento,
  });
}
```
<br>
A classe Artista contém dados relacionados a artista, incluindo seu nome, data de nascimento, imagem, e descrições sobre sua carreira, com dois conjuntos de informações adicionais (imagens e descrições). Essa classe visa fornecer um perfil completo do artista, incluindo marcos e eventos importantes que marcaram sua trajetória, e será usada para mostrar sua biografia no app.

## Empresa
``` dart
class Empresa {
  final String nome;
  final int fundacao;
  final String logo;
  final String descricao;
  final String jogo;
  final String img;

  Empresa({
    required this.nome,
    required this.fundacao,
    required this.logo,
    required this.descricao,
    required this.jogo,
    required this.img,
  });
}

```
<br>
A classe Empresa armazena informações sobre uma empresa, como nome, ano de fundação, logo, descrição, o jogo associado a ela e uma imagem. Ela é útil para fornecer aos usuários informações sobre as empresas que a artista participou, ajudando a contextualizar o envolvimento da artista com as empresas e os projetos de games.

## Link
``` dart
class Link {
  final String titulo;
  final String img;
  final String url;
  final bool tipo;

  Link({
    required this.titulo,
    required this.img,
    required this.url,
    required this.tipo,
  });

  Future<void> IrParaSite() async {
    final Uri uri = Uri.parse(url);
    if (!await launchUrl(
      uri,
      mode: LaunchMode.externalApplication,
    )) {
      throw "Cannot launch $url";
    }
  }

  void IrParaPagina(BuildContext context) {
    Navigator.of(context).pushNamed(url);
  }

  Future<void> navegar(BuildContext context) async {
    if (tipo) {
      await IrParaSite(); 
    } else {
      IrParaPagina(context); 
    }
  }
}
```
<br>
A classe Link representa um link com atributos como título, imagem, URL e tipo (interno ou externo). Ela facilita a navegação no aplicativo, podendo redirecionar o usuário para um site externo ou para uma página interna do aplicativo, dependendo do tipo de link. Isso permite que o aplicativo tenha links dinâmicos para websites ou outras páginas dentro da plataforma, oferecendo uma navegação fluida e contextualizada.<br><br>
Os métodos fornecem funcionalidades para navegar tanto para links externos quanto para páginas internas do aplicativo. O método IrParaSite abre um link externo em um navegador, utilizando a biblioteca url_launcher e, caso o link não possa ser aberto, gera uma exceção. O método IrParaPagina navega para uma página interna do aplicativo, utilizando o Navigator para empurrar uma nova rota para a pilha de navegação. Já o método navegar decide qual ação tomar com base no atributo tipo; se for true, chama o método IrParaSite para abrir um link externo, e se for false, chama IrParaPagina para navegar para uma página interna, proporcionando flexibilidade na navegação entre links externos e internos.
