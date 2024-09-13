<h2>Diagrama</h2>
<p>
  <img src="https://github.com/user-attachments/assets/f3d6eee2-4046-469a-94f0-f37154b6d2a2" alt="caso-de-uso" width="800"/>
</p>

<h2>Atores</h2>
<UL>
<LI><b>Passageiro</b>: Usuário que utiliza o sistema para pedir corridas; </LI>
<LI><b>Piloto</b>: Usuário condutor que aceita e executa as corridas solicitadas pelo passageiro; </LI>
<LI><b>Google Maps</b>: Um sistema externo responsável por fornecer rotas para as corridas; </LI>
<LI><b>Google Gmail</b>: Um sistema externo responsável por fornecer o serviço de autenticação; </LI>
<LI><b>Asaas</b>: Um sistema externo usado para processar pagamentos. </LI>
</UL>

<h2>Casos de Uso</h2>
<h3>Login</h3>
<ul>
<li> O login é um caso de uso necessário para que os usuários possam realizar ações dentro do sistema da Motocar. Ele pode ser feito utilizando o serviço externo do Google Maps ou pelo próprio sistema da Motocar.</li>
</ul>

<h3>Passageiro</h3>
<ul>
<li><b>Solicita Corridas</b>: O passageiro usa essa funcionalidade para pedir uma corrida, esse caso de uso inclui a interação com <i>Fornece Rotas</i> e <i>Calcula dados relevantes</i>, fornecidos pelo Google Maps. Além disso, também é necessário que o usuário tenha feito <i>Login</i>;</li>
<li><b>Paga Corridas</b>: Quando o passageiro paga pela corrida, este caso de uso inclui o serviço <i>Processa Pagamento</i> fornecido pelo Asaas;</li>
<li><b>Lista Corridas</b>: O passageiro pode visualizar uma lista com seu histórico de corridas;</li>
<li><b>Torna-se Piloto</b>: Um passageiro pode decidir se tornar piloto no sistema, migrando de perfil após adicionar os documentos necessários;</li>
</ul>

<h3>Piloto</h3>
<ul>
<li><b>Aceita Corridas</b>: O piloto aceita as corridas que foram solicitadas pelos passageiros;</li>
<li><b>Executa Corridas</b>: É executado após o piloto aceitar a corrida do passageiro. Este caso de uso inclui a necessidade de <i>Login</i> e <i>Calcula dados relevantes</i> para fornecer informações essenciais para a execução da corrida;</li>
<li><b>Faz Saque</b>: O piloto pode sacar os ganhos de suas corridas;</li>
<li><b>Lista Corridas</b>: O Piloto pode visualizar uma lista com seu histórico de corridas.</li>
</ul>