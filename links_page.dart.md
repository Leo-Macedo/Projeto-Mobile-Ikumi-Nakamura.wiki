# links_page.dart

Essa página mostra os links da Ikumi, de sua empresa e seu jogo.<br><br>

![image](https://github.com/user-attachments/assets/4654021a-c174-47db-8629-af617e1542fd)

## Estrutura da tela

``` dart
import 'package:flutter/material.dart';

import 'classes.dart';

class LinkPage extends StatefulWidget {
  @override
  State<LinkPage> createState() {
    return LinkPageState();
  }
}

class LinkPageState extends State<LinkPage> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Row(
          children: [
            Icon(Icons.link, color: Color.fromARGB(255, 241, 203, 252)),
            SizedBox(width: 8),
            Text(
              'Links',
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
            child: Image.asset('assets/img/ikumitop.jpg', fit: BoxFit.cover)),
        Container(color: Color.fromARGB(1, 88, 42, 114).withOpacity(0.5)),
        Container(
          padding: EdgeInsets.all(16.0),
          width: double.infinity,
          height: double.infinity,
          child: Column(
            children: [
              Text(
                'Links',
                style: TextStyle(
                    fontSize: 30,
                    fontWeight: FontWeight.bold,
                    color: Color.fromARGB(255, 255, 255, 255)),
              ),
              SizedBox(height: 20), // Espaço entre o texto e a lista
              Expanded(
                // Envolve o ListView em um Expanded
                child: ListView.builder(
                  itemCount: links.length,
                  itemBuilder: (context, index) {
                    return LinkWidget(link: links[index]);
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
Um layout organizado com Scaffold, AppBar, e Stack. A AppBar exibe o título da página e um ícone de links, criando um cabeçalho temático. No corpo da página, um Stack organiza os elementos visuais: uma imagem de fundo, ajustada dentro de um SizedBox que cobre a tela, e um Container sobreposto que aplica um leve efeito escurecido para destacar o conteúdo principal. O Stack também inclui um ListView.builder, que gera uma lista dinâmica de LinkWidget.

## Widget Link

``` dart
class LinkWidget extends StatelessWidget {
  final Link link;
  
  LinkWidget({required this.link});

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Container(height: 20),
        Container(
          width: 400, 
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
                  width: 30, 
                  height: 30, 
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
      ],
    );
  }
}

```
<br>
È um widget personalizado que recebe um objeto Link e exibe um botão estilizado. Esse botão inclui uma imagem e um título centralizados, exibidos dentro de um Row. A estrutura é feita usando um Column que organiza o botão e adiciona um espaçamento acima dele. O botão em si é um ElevatedButton configurado com tamanho mínimo e bordas arredondadas. Ao ser pressionado, ele executa a função navegar do objeto Link, permitindo o direcionamento aos sites.

## Classe link e lista

``` dart
List<Link> links = [
  Link(
    titulo: 'X Ikumi Nakamura',
    img: 'assets/img/x.png',
    url:
        'https://twitter.com/nakamura193?ref_src=twsrc%5Egoogle%7Ctwcamp%5Eserp%7Ctwgr%5Eauthor',
    tipo: true,
  ),
  Link(
    titulo: 'Instagram Unseen',
    img: 'assets/img/instagram.png',
    url: 'https://www.instagram.com/unseentokyo',
    tipo: true,
  ),
  Link(
    titulo: 'Site Unseen',
    img: 'assets/img/unseen2.png',
    url: 'https://www.unseen-tokyo.com/',
    tipo: true,
  ),
  Link(
    titulo: 'Linkedin Unseen',
    img: 'assets/img/linke.png',
    url: 'https://www.linkedin.com/company/unseentokyo/',
    tipo: true,
  ),
  Link(
    titulo: 'Youtube Unseen',
    img: 'assets/img/you.png',
    url: 'https://www.youtube.com/@UNSEENTOKYO/videos',
    tipo: true,
  ),
  Link(
    titulo: 'Loja Kemuri',
    img: 'assets/img/kemuri.png',
    url: 'https://kmrstore.com/',
    tipo: true,
  ),
  
];

```
<br>
A classe Link é usada para definir os links que aparecerão nos botões. Cada Link tem um título, uma imagem de ícone, uma URL e um tipo que indica se o link é interno ou externo. Na LinkPage, uma lista de objetos Link chamada links é passada para o ListView.builder, que cria dinamicamente os links. Quando o usuário clica em um botão, o método navegar é chamado, e a navegação é tratada com base no tipo de link, nesse caso todos direcionam para os sites.