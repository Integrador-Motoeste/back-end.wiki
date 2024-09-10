| Endpoint           | Método     | Descrição                |Código de Resposta        |
|--------------------|------------|--------------------------|--------------------------|
| /user/register/  | POST       | Cadastro de novo usuário    |201|
| /user/login/  | POST       | Realizar login de um usuário    |201|
| /user/{id}/profile/  | GET| Retornar dados do usuário    |200|
| /user/{id}/profile/update/  | PUT| Atualizar dados do usuário    |201|
| /user/{id}/register/pilot/  | POST       | Criar um piloto associado com o usuário    |201|
| /user/logout/  | POST       | Realizar logout do usuário    |200|
| /ride/create/  | POST       | Criar uma corrida    |201|
| /ride/{id}/get_nearby_pilots/  | GET| Retorna pilotos próximos    |200|
| /ride/{id}/send_ride_request/  | POST       | Envia uma solicitação em formato de notificação para o piloto    |201|
| /ride/{id}/update/  | PUT| Atualizar dados da corrida    |201|
| /api/motorcycle/  | POST, GET| Cria e lista veículos    |201, 200|
| /api/motorcycle/{id}/  | GET, PUT, PATCH, DELETE| Retorna, Edita e deleta veículos     |201|
| /api/pilots/  | POST, GET| Cria e lista pilotos    |201, 200|
| /api/pilots/{id}/  | GET, PUT, PATCH, DELETE| Retorna, edita e deleta veículos    |201|
| /api/ratings/  | POST, GET| Cria e lista avaliações    |201, 200|
| /api/ratings/{id}/  | GET, PUT, PATCH, DELETE| Retorna, edita e deleta avaliações    |201|
| /api/rides/  | POST, GET| Cria e lista corridas    |201, 200|
| /api/rides/{id}/  | GET, PUT, PATCH, DELETE| Retorna, edita e deleta veículos    |201|
| /api/rides/{id}/cancel/  | GET| Cancela uma corrida    |200|
| /api/rides/{id}/finish/  | GET| Termina uma corrida    |200|
| /api/rides/{id}/start/  | GET| Inicia uma corrida    |200|
| /api/token/  | POST| Gera um token JWT para autenticação    |200|
| /api/token/refresh/  | POST| Gera um token JWT de refresh    |200|
| /api/users/  | POST, GET| Cria e lista usuários    |201, 200|
| /api/users/{id}/  | GET, PUT, PATCH, DELETE| Retorna, edita e deleta usuários    |201|
