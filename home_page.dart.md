# home_page.dart
Essa é a tela inicial do app, ela contém botões que navega para as outras telas. 
<br> <br>
![image](https://github.com/user-attachments/assets/65138926-e840-4e72-8ade-8edf5a30c7af)
<br>
## Estrutura da tela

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

## Widget Botão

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

## Classe Link e lista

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
