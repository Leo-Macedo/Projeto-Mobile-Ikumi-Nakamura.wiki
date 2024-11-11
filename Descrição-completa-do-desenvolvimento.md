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

## HistoriaPage.dart
Essa página mostra todos os detalhes da história de Ikumi Nakamura.<br>
![s (2)](https://github.com/user-attachments/assets/67cac039-d38e-4354-862b-c8eccd5ea7a9)

### Estrutura da página
``` dart
import 'package:flutter/material.dart';

import 'classes.dart';
import 'jogo_Page.dart';

class HistoriaPage extends StatefulWidget {
  @override
  State<HistoriaPage> createState() {
    return HistoriaPageState();
  }
}

class HistoriaPageState extends State<HistoriaPage> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Row(
          children: [
            Icon(Icons.description, color: Color.fromARGB(255, 241, 203, 252)),
            SizedBox(width: 8),
            Text(
              'História',
              style: TextStyle(
                fontSize: 30,
                color: Color.fromARGB(255, 241, 203, 252),
              ),
            ),
          ],
        ),
      ),
      body: Stack(children: [
        SizedBox(
            height: MediaQuery.of(context).size.height,
            child: Image.asset('assets/img/ikumi2.jpg', fit: BoxFit.cover)),
        Container(color: Color.fromARGB(1, 88, 42, 114).withOpacity(0.7)),
        Container(
          padding: EdgeInsets.all(16.0),
          width: double.infinity,
          height: double.infinity,
          child: ListView.builder(
            itemCount: artista.length,
            itemBuilder: (context, index) {
              return ArtistaWidget(
                nome: artista[index].nome,
                nascimento: artista[index].nascimento,
                img: artista[index].img,
                descricao: artista[index].descricao,
                titulo: artista[index].titulo,
                img2: artista[index].img2,
                descricao2: artista[index].descricao2,
                titulo2: artista[index].titulo2,
              );
            },
          ),
        ),
      ]),
    );
  }
}
```

<br>
No começo, o Scaffold é utilizado para criar a estrutura básica da tela, contendo a AppBar (barra de título) e o body. Dentro do body, um Stack é usado para sobrepor o conteúdo, começando com uma imagem de fundo carregada pelo Image.asset. O Container é utilizado para aplicar um filtro de transparência sobre a imagem de fundo. Dentro do Stack, também é usado um ListView.builder para construir a lista de itens de forma dinâmica, com cada item sendo um ArtistaWidget.

### Widget Artista

``` dart
class ArtistaWidget extends StatelessWidget {
  final String nome;
  final String nascimento;

  final String img;
  final String descricao;
  final String titulo;
  final String img2;
  final String descricao2;
  final String titulo2;

  ArtistaWidget({
    required this.nome,
    required this.img,
    required this.descricao,
    required this.titulo,
    required this.img2,
    required this.descricao2,
    required this.titulo2,
    required this.nascimento,
  });

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: EdgeInsets.all(16.0),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.center,
        children: [
          Text(
            titulo,
            style: const TextStyle(
              fontSize: 30,
              fontWeight: FontWeight.bold,
              color: Color.fromARGB(255, 221, 199, 244),
            ),
            textAlign: TextAlign.center,
          ),
          const SizedBox(height: 16.0),
          ClipOval(
            child: Image.asset(
              img,
              width: 300,
              height: 300,
              fit: BoxFit.cover,
            ),
          ),
          const SizedBox(height: 16.0),
          Card(
            color: Color.fromARGB(255, 0, 0, 0).withOpacity(0.8),
            child: Padding(
              padding: const EdgeInsets.all(16.0),
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  TextTitulo(texto: "Nome Completo:", tipo: true),
                  TextTitulo(texto: nome, tipo: false),
                  const SizedBox(height: 10),
                  TextTitulo(texto: "Nascimento:", tipo: true),
                  TextTitulo(texto: nascimento, tipo: false),
                  const SizedBox(height: 10),
                  TextTitulo(texto: "História:", tipo: true),
                  TextTitulo(texto: descricao, tipo: false),
                  const SizedBox(height: 10),
                ],
              ),
            ),
          ),
          Container(height: 50,),
          Text(
            titulo2,
            style: const TextStyle(
              fontSize: 30,
              fontWeight: FontWeight.bold,
              color: Color.fromARGB(255, 221, 199, 244),
            ),
            textAlign: TextAlign.center,
          ),
          const SizedBox(height: 16.0),
          ClipOval(
            child: Image.asset(
              img2,
              width: 300,
              height: 300,
              fit: BoxFit.cover,
            ),
          ),
          const SizedBox(height: 16.0),
          Card(
            color: Color.fromARGB(255, 0, 0, 0).withOpacity(0.8),
            child: Padding(
              padding: const EdgeInsets.all(16.0),
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  TextTitulo(texto: descricao2, tipo: false),
                  const SizedBox(height: 10),
                ],
              ),
            ),
          ),
        ],
      ),
    );
  }
}
```

<br>
Dentro do ArtistaWidget, os principais widgets utilizados são o Padding para adicionar espaçamento, Column para organizar os elementos em uma coluna, e o Text para exibir textos, como os títulos e as descrições. O ClipOval é usado para exibir a imagem do artista em formato circular. O Card é utilizado para agrupar informações sobre o artista, e dentro dele, o Padding e o Column ajudam a organizar os textos.

### Classe Artista e lista
``` dart
List<Artista> artista = [
  Artista(
    titulo: 'Ikumi Nakamura: A Artista por Trás do Terror e da Fantasia',
    nome: 'Ikumi Nakamura',
    nascimento: '8 de outubro de 1985 no Japão',
    descricao:
        'Ikumi Nakamura (中村 育美) é uma artista e diretora de videogame japonesa, amplamente reconhecida por seu trabalho na Tango Gameworks, onde atuou como artista em The Evil Within (2014) e The Evil Within 2 (2017),além de ter sido diretora criativa de Ghostwire: Tokyo.\n\n'
        'Antes de sua passagem pela Tango, Ikumi também fez arte para Ōkami (2006) no Clover Studio e para Bayonetta (2009) na PlatinumGames.\n\n'
        'Atualmente, ela dirige seu próprio estúdio de jogos independente, chamado Unseen.',
    img: 'assets/img/ikumi1.jpg',
    titulo2: 'Vida Pessoal e Formação',
    img2: 'assets/img/ikumi3.jpg',
    descricao2:
        'Desde a infância, Ikumi tinha uma forte conexão com o universo do terror, alimentada por momentos compartilhados com seu pai, assistindo a filmes de horror e jogando séries como Resident Evil e Devil May Cry, ambas da Capcom.\n\n'
        'Essa paixão por jogos e a admiração pela Capcom despertaram nela o desejo de um dia fazer parte do estúdio.\n\n'
        'No entanto, sua vida tomou um rumo difícil quando seu pai faleceu em um acidente de motocicleta durante seu tempo na universidade. Essa tragédia apenas reforçou sua determinação de seguir uma carreira na Capcom.\n\n'
        'Para isso, Ikumi frequentou uma escola de arte em Tóquio e, posteriormente, estudou design de jogos na Amusement Media Academy.',
  )
];

```

<br>
A classe Artista é utilizada para fornecer os dados que são exibidos na tela. Ela é utilizada para preencher as informações de cada item da lista no ListView.builder. Cada instância de Artista contém detalhes como nome, nascimento, descrição e imagens, que são passados como parâmetros para o ArtistaWidget. Esses dados são usados dentro do ArtistaWidget para exibir as informações de cada artista de forma visualmente organizada.

