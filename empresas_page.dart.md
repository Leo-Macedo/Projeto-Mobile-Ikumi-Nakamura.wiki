# empresas_page.dart

Essa página mostra as empresas em que Ikumi trabalhou.<br><br>

![s (3)](https://github.com/user-attachments/assets/765c811c-dea1-49a9-a442-ca2a6d58a33f)


## Estrutura da tela

``` dart
import 'package:flutter/material.dart';
import 'classes.dart';
import 'jogo_Page.dart';

class EmpresasPage extends StatefulWidget {
  @override
  State<EmpresasPage> createState() {
    return EmpresasPageState();
  }
}

class EmpresasPageState extends State<EmpresasPage> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Row(
          children: [
            Icon(Icons.apartment, color: Color.fromARGB(255, 241, 203, 252)),
            SizedBox(width: 8),
            Text(
              'Empresas',
              style: TextStyle(
                fontSize: MediaQuery.of(context).size.width * 0.05,
                color: Color.fromARGB(255, 241, 203, 252),
              ),
            ),
          ],
        ),
      ),
      body: Stack(
        children: [
          SizedBox(
            height: MediaQuery.of(context).size.height,
            child: Image.asset('assets/img/ikumi.jpg', fit: BoxFit.cover),
          ),
          Container(color: Color.fromARGB(1, 88, 42, 114).withOpacity(1)),
          Container(
            width: double.infinity,
            height: double.infinity,
            child: ListView.builder(
              itemCount: empresas.length,
              itemBuilder: (context, index) {
                return EmpresasWidget(empresa: empresas[index]);
              },
            ),
          ),
        ],
      ),
    );
  }
}
```
<br>
Um layout organizado com Scaffold, AppBar, e Stack. A AppBar exibe o título da página e um ícone de empresas, criando um cabeçalho temático. No corpo da página, um Stack organiza os elementos visuais: uma imagem de fundo, ajustada dentro de um SizedBox que cobre a tela, e um Container sobreposto que aplica um leve efeito escurecido para destacar o conteúdo principal. O Stack também inclui um ListView.builder, que gera uma lista dinâmica de EmpresasWidget.

## Widget Empresas

``` dart
class EmpresasWidget extends StatelessWidget {
  final Empresa empresa;

  EmpresasWidget({required this.empresa});

  @override
  Widget build(BuildContext context) {
    double screenWidth = MediaQuery.of(context).size.width;
    double screenHeight = MediaQuery.of(context).size.height;

    return Stack(
      children: [
        SizedBox(
          height: 850,
          child: Image.asset(
            empresa.img,
            fit: BoxFit.cover,
          ),
        ),
        Card(
          margin: EdgeInsets.all(screenWidth * 0.04),
          color: Color.fromARGB(255, 0, 0, 0).withOpacity(0.8),
          child: Padding(
            padding: EdgeInsets.all(screenWidth * 0.04),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Center(
                  child: Column(
                    children: [
                      Text(
                        empresa.nome,
                        textAlign: TextAlign.center,
                        style: TextStyle(
                          fontSize: screenWidth * 0.08,
                          fontWeight: FontWeight.bold,
                          color: Color.fromARGB(255, 221, 199, 244),
                        ),
                      ),
                      SizedBox(height: screenHeight * 0.02),
                      Image.asset(
                        empresa.logo,
                        width: screenWidth * 0.2,
                        height: screenWidth * 0.2,
                        fit: BoxFit.cover,
                      ),
                    ],
                  ),
                ),
                SizedBox(height: screenHeight * 0.02),
                TextTitulo(texto: "Fundação:", tipo: true),
                TextTitulo(texto: "${empresa.fundacao}", tipo: false),
                SizedBox(height: screenHeight * 0.01),
                TextTitulo(texto: "Descrição:", tipo: true),
                TextTitulo(texto: empresa.descricao, tipo: false),
                SizedBox(height: screenHeight * 0.01),
                TextTitulo(texto: "Jogos:", tipo: true),
                TextTitulo(texto: empresa.jogo, tipo: false),
                SizedBox(height: screenHeight * 0.02),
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
Um widget criado para exibir os detalhes de cada empresas individualmente. Cada EmpresasWidget contém uma imagem e um Card semi-transparente, que mostra informações como o nome da empresa, logo, fundação, descrição e seus jogos, com o uso de Text e estilização para destacar os títulos e descrições e uma imagem relacionada com a empresa de fundo. Sendo responsivo com o tamanho da tela do usuário. Essa estrutura torna a navegação intuitiva e facilita a leitura, destacando visualmente cada empresa.

## Classe jogo e lista

``` dart
List<Empresa> empresas = [
  Empresa(
    nome: 'Capcom',
    fundacao: 2004,
    logo: 'assets/img/capcomlogo1.png',
    descricao:
        'Após se candidatar duas vezes, Ikumi Nakamura foi contratada pela Capcom em 2004. Ela se juntou ao Clover Studio, onde teve a oportunidade de criar a arte de fundo para Ōkami (2006), um jogo que se tornaria um clássico e a colocaria no mapa da indústria de jogos.',
    jogo: 'Ōkami (2006)',
    img: 'assets/img/capcomjogo.jpg',
  ),
  Empresa(
    nome: 'PlatinumGames',
    fundacao: 2006,
    logo: 'assets/img/platinumlogo1.png',
    descricao:
        'Ikumi seguiu seus colegas da Capcom ao fundarem a PlatinumGames. No início do estúdio, apresentou uma ideia para um jogo original para Nintendo DS, mas o projeto foi cancelado após a Nintendo não demonstrar interesse. Apesar disso, ela contribuiu como artista conceitual em Bayonetta (2009) e trabalhou brevemente como diretora de arte em Scalebound antes de deixar a empresa.',
    jogo: 'Bayonetta (2009)',
    img: 'assets/img/platinumjogo.png',
  ),
  Empresa(
    nome: 'Tango Gameworks',
    fundacao: 2010,
    logo: 'assets/img/tangologo.png',
    descricao:
        'Em 2010, Ikumi se uniu a Shinji Mikami na Tango Gameworks. Durante sua passagem pelo estúdio, ela atuou como artista em The Evil Within (2014) e The Evil Within 2 (2017), além de ser nomeada diretora criativa de Ghostwire: Tokyo. Sua apresentação na E3 2019 foi um dos pontos altos da coletiva de imprensa da Bethesda Softworks, destacando seu talento e visão criativa. No entanto, em 2019, ela deixou o projeto e a empresa devido ao declínio de sua saúde, causado pelo estresse da dinâmica desenvolvedor-editora e pela pressão sobre o controle do projeto.',
    jogo:
        'The Evil Within (2014), The Evil Within 2 (2017), Ghostwire: Tokyo (2022)',
    img: 'assets/img/tangojogo.png',
  ),
  Empresa(
    nome: 'Unseen',
    fundacao: 2021,
    logo: 'assets/img/unseen.png',
    descricao:
        'Após deixar a Tango Gameworks, Ikumi fez trabalhos de consultoria e freelance. Em março de 2021, anunciou a criação de seu próprio estúdio de jogos independente, chamado Unseen, que foi formalmente revelado no ano seguinte. A intenção de Ikumi é desenvolver novas propriedades intelectuais (IPs) que se expandam para diferentes mídias de entretenimento, mantendo o foco em jogos que explorem mistério, terror, ficção científica e elementos sobrenaturais. O primeiro jogo do estúdio, Kemuri, foi revelado no The Game Awards 2023, prometendo uma nova e intrigante experiência aos jogadores.',
    jogo: 'Kemuri',
    img: 'assets/img/unseenjogo.png',
  ),
];

```
<br>
Os dados de cada empresa são armazenados em instâncias da classe Empresa, que organiza atributos como nome, img, descricao, fundação e jogo. Esses objetos são passados ao EmpresasWidget no ListView.builder, permitindo uma exibição padronizada das empresas.