# Diagrama de Classes
![Diagrama de Classes App mobile drawio](https://github.com/user-attachments/assets/89dc9ab8-2df1-494c-b745-b3955ead429f)
## Classes:
### Jogo: 
Esta classe representa os jogos em que a artista participou. Ela armazena informações relevantes, permitindo que o aplicativo exiba detalhes sobre cada jogo.<br>
Possui os atributos nome: String, img: String, descricao: String, ano: int e participacao: String, que fornecem informações sobre o jogo, sua imagem, uma descrição, o ano de lançamento e o tipo de participação da artista.

### Artista: 
Representa a artista, armazenando suas informações pessoais e profissionais. Esta classe permite que o aplicativo mantenha um perfil completo da artista. <br>
Contém os atributos titulo: String, nome: String, nascimento: String, img: String e descricao: String, que descrevem o título da artista, seu nome completo, data de nascimento, imagem e biografia.

### Empresa: 
Esta classe representa as empresas com as quais a artista trabalhou. Armazena informações sobre a experiência profissional da artista.<br>
Inclui os atributos nome: String, fundacao: String, logo: String, descricao: String e jogos: Jogo, que contêm o nome da empresa, ano de fundação, logo, descrição do trabalho realizado e um objeto representando um jogo desenvolvido pela empresa.

### Link:
Facilita a navegação entre telas do aplicativo e direciona para sites ou portfólios da artista. Essa classe é útil para proporcionar acesso fácil a informações externas. <br>
Possui os atributos titulo: String, img: String, url: String e tipo: bool, que fornecem o título do link, a imagem associada, a URL do site ou portfólio e um tipo que indica se é um site ou página.
