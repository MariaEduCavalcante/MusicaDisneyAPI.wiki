Rotas para interagir e fazer mudanças nas tabelas.
* ## Song
Método | Endpoint | Funcionalidade | Parâmetro
:----:|:------:|:-----:|:-----:
GET|/MusicDisney/Song|Consultar todas as músicas
GET|/MusicDisney/Song/{name}|Consultar músicas por um filme|Nome do filme

* ## Film
Método | Endpoint | Funcionalidade | Parâmetro
:----:|:------:|:-----:|:-----:
GET|/MusicDisney/Film|Consultar todos os filmes
GET|/MusicDisney/Film/{id}|Consultar filmes pela categoria|1 ou 2 (Animação ou Live-Action)
PUT|/MusicDisney/Film|Atualizar a avaliação de um filme específico|Rating e nome do filme

* ## Composer
Método | Endpoint | Funcionalidade | Parâmetro
:----:|:------:|:-----:|:-----:
GET|/MusicDisney/Composer|Consultar todos com compositores
GET|/MusicDisney/Composer/{name}|Consultar um compositor específico por nome|Nome do compositor
POST|/MusicDisney/Composer|Adiciona um novo compositor

* ## Favorites
Método | Endpoint | Funcionalidade | Parâmetro
:----:|:------:|:-----:|:-----:
GET|/MusicDisney/Favorites|Consultar todos os favoritos
PUT|/MusicDisney/Favorites|Atualizar a música de determinada posição|id da posição(1-5) e id da música





