# Descrição completa do desenvolvimento
## main.dart
``` dart
import 'package:flutter/material.dart';

import 'app_Widget.dart';

main() {
  runApp(AppWidget());
}
```
<br>
A função main() é o ponto de entrada principal de um aplicativo Flutter. Ela chama o método runApp(), que inicia a execução do aplicativo e passa o widget que deve ser exibido inicialmente. No caso, o widget AppWidget() é passado como parâmetro para o runApp(), fazendo com que ele seja renderizado como a primeira tela da aplicação.

## app_Widget.dart
``` dart
import 'package:flutter/material.dart';

import 'empresas_page.dart';
import 'historia_page.dart';
import 'home_Page.dart';
import 'jogo_Page.dart';
import 'links_Page.dart';

MaterialColor createMaterialColor(Color color) {
  Map<int, Color> swatch = {
    50: color.withOpacity(0.1),
    100: color.withOpacity(0.2),
    200: color.withOpacity(0.3),
    300: color.withOpacity(0.4),
    400: color.withOpacity(0.5),
    500: color.withOpacity(0.6),
    600: color.withOpacity(0.7),
    700: color.withOpacity(0.8),
    800: color.withOpacity(0.9),
    900: color,
  };
  return MaterialColor(color.value, swatch);
}

class AppWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: ThemeData(
        primarySwatch: createMaterialColor(Color.fromARGB(255, 52, 14, 58)), 
      ),
      initialRoute: '/',
      routes: {
        '/': (context) => HomePage(),
        '/jogo': (context) => JogoPage(),
        '/historia': (context) => HistoriaPage(),
        '/empresa': (context) => EmpresasPage(),
        '/links': (context) => LinkPage(),
      },
    );
  }
}

```
<br>
O AppWidget é o widget central do aplicativo, responsável por configurar o tema e gerenciar a navegação entre diferentes telas. Ele utiliza o widget MaterialApp, definindo um tema customizado com a cor primária gerada pela função createMaterialColor. Além disso, mapeia as rotas de navegação, permitindo que o aplicativo navegue entre páginas como HomePage, JogoPage, HistoriaPage, EmpresasPage e LinkPage. 

## classes.dart
### Jogo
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


### Artista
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

### Empresa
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

### Link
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

## HomePage.dart
![image](https://github.com/user-attachments/assets/65138926-e840-4e72-8ade-8edf5a30c7af)
<br>
### Estrutura da tela

``` dart
import 'package:flutter/material.dart';

import 'classes.dart';


class HomePage extends StatefulWidget {
  @override
  State<HomePage> createState() {
    return HomePageState();
  }
}

class HomePageState extends State<HomePage> {
  int counter = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Stack(children: [
        SizedBox(
          height: MediaQuery.of(context).size.height,
          child: Image.asset('assets/img/ikumi5.jpg', fit: BoxFit.cover),
        ),
        Container(
          color: Colors.black.withOpacity(0.01),
        ),
        Container(
          padding: EdgeInsets.all(16.0),
          width: double.infinity,
          height: double.infinity,
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.center,
            children: [
              Container(height: 200),
              Image.asset(
                  'assets/img/textikuna.png',
                  width: 500,
                  height: 100,
                ),
              Container(height: 50),
              Expanded(
                // Envolve o ListView em um Expanded
                child: ListView.builder(
                  itemCount: botoes.length,
                  itemBuilder: (context, index) {
                    return Botao(link: botoes[index]);
                  },
                ),
              ),
            ],
          ),
        ),
      ]),
    );
  }
}
```

<br>

A HomePage é construída com um Scaffold, que fornece a estrutura básica da tela, incluindo um Stack que permite sobrepor elementos. Dentro do Stack, há três containers:
* Um SizedBox que exibe uma imagem de fundo.
* Um Container com opacidade reduzida para criar um efeito de sobreposição sutil.
* Outro Container que contém um layout em Column com o título (imagem) e a lista de botões. A Column tem um Image.assest com o nome da artista no topo e um ListView.builder para gerar os botões dinamicamente a partir de uma lista.

### Widget Botão

``` dart
class Botao extends StatelessWidget {
  final Link link;

  Botao({required this.link});

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Container(
          width: 200, 
          child: ElevatedButton(
            style: ElevatedButton.styleFrom(
              minimumSize: Size(400, 60),
              shape: RoundedRectangleBorder(
                borderRadius: BorderRadius.circular(30),
              ),
            ),
            onPressed: () {
              link.navegar(context);
            },
            child: Row(
              mainAxisAlignment:
                  MainAxisAlignment.center, 
              children: [
                Image.asset(
                  link.img,
                  width: 35,
                  height: 35,
                ),
                SizedBox(width: 10), 
                Text(
                  link.titulo,
                  style: TextStyle(
                    fontSize: 20,
                    color: Color.fromARGB(255, 241, 203, 252),
                  ),
                ),
              ],
            ),
          ),
        ),
        Container(height: 20),
      ],
    );
  }
}
```

<br>

O widget Botao é responsável por criar um botão que será exibido em uma lista. Ele recebe um objeto Link e utiliza as informações desse objeto (como ícone e título) para renderizar o botão com bordas arredondadas e um fundo personalizado. Ao ser pressionado, o botão chama o método navegar da classe Link, que decide se irá redirecionar para uma página interna ou externa, dependendo do valor da propriedade tipo do objeto Link. O botão é composto pelo widget ElevatedButton para o botão propriamente dito, Text para exibir o título e Image.asset para o ícone.

### Classe Link e lista

``` dart
List<Link> botoes = [
  Link(
    titulo: 'História',
    img: 'assets/img/historia.png', 
    url: '/historia',
    tipo: false,
  ),
  Link(
    titulo: 'Jogos',
    img: 'assets/img/jogos.png', 
    url: '/jogo',
    tipo: false,
  ),
  Link(
    titulo: 'Empresas',
    img: 'assets/img/empresas.png', 
    url: '/empresa',
    tipo: false,
  ),
  Link(
    titulo: 'Links',
    img: 'assets/img/links.png', 
    url: '/links',
    tipo: false,
  ),
];
```

<br>

A classe Link é usada para definir os links que aparecerão nos botões da página inicial. Cada Link tem um título, uma imagem de ícone, uma URL e um tipo que indica se o link é interno ou externo. Na HomePage, uma lista de objetos Link chamada botoes é passada para o ListView.builder, que cria dinamicamente os botões. Quando o usuário clica em um botão, o método navegar é chamado, e a navegação é tratada com base no tipo de link, nesse caso todos direcionam para uma página interna.