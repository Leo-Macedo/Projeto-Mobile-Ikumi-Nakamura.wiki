# main.dart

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

