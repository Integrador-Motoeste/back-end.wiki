<h1>Descrição</h1>
<p>A implementação dos logs de auditoria foi feito utilizando a biblioteca nativa do django chamada de <i>Django Simple History</i>. Esta biblioteca atua criando uma nova tabela que pode ser definida inserindo uma chave estrangeira com um tipo específico fornecido pela própria biblioteca. Ao ser inserida, as tabelas de auditoria serão criadas automaticamente para cada chave correspondente. Neste projeto, a tabela escolhida para inserção do registro de auditoria foi a de corridas, que é seu elemento mais importante e também seu foco.</p>

***

<h3>Como importar e utilizar</h3>

```Python
from simple_history.models import HistoricalRecords

history = HistoricalRecords(verbose_name=_("Registro de Auditoria"))
```

***

<h3>Tabela Corrida</h3>
<table>
  <thead>
    <tr>
      <th colspan="3">Corrida</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>PK</td>
      <td>id_corrida</td>
      <td></td>
    </tr>
    <tr>
      <td>FK</td>
      <td>id_piloto</td>
      <td>integer</td>
    </tr>
    <tr>
      <td>FK</td>
      <td>id_usuario</td>
      <td>integer</td>
    </tr>
    <tr>
      <td>FK</td>
      <td>id_history</td>
      <td>integer</td>
    </tr>
    <tr>
      <td></td>
      <td>local_saida</td>
      <td>varchar</td>
    </tr>
    <tr>
      <td></td>
      <td>local_chegada</td>
      <td>varchar</td>
    </tr>
    <tr>
      <td></td>
      <td>data_hora_inicio</td>
      <td>timestamp</td>
    </tr>
    <tr>
      <td></td>
      <td>data_hora_fim</td>
      <td>timestamp</td>
    </tr>
    <tr>
      <td></td>
      <td>valor</td>
      <td>float</td>
    </tr>
    <tr>
      <td></td>
      <td>duracao</td>
      <td>time</td>
    </tr>
    <tr>
      <td></td>
      <td>distancia</td>
      <td>float</td>
    </tr>
    <tr>
      <td></td>
      <td>status</td>
      <td>varchar</td>
    </tr>
  </tbody>
</table>

<p><i>id_history</i> é o atributo utilizado para o registro de auditoria</p>

***

<h3>Tabela para o histórico de corridas</h3>
<table>
  <thead>
    <tr>
      <th colspan="3">HistoricalCorrida</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>PK</td>
      <td>id_history</td>
      <td></td>
    </tr>
    <tr>
      <td>FK</td>
      <td>id_history_user</td>
      <td>integer</td>
    </tr>
    <tr>
      <td>FK</td>
      <td>id_piloto</td>
      <td>integer</td>
    </tr>
    <tr>
      <td>FK</td>
      <td>id_usuario</td>
      <td>integer</td>
    </tr>
    <tr>
      <td></td>
      <td>history_change_reason</td>
      <td>varchar</td>
    </tr>
    <tr>
      <td></td>
      <td>history_type</td>
      <td>varchar</td>
    </tr>
    <tr>
      <td></td>
      <td>history_date</td>
      <td>timestamp</td>
    </tr>
    <tr>
      <td></td>
      <td>local_saida</td>
      <td>varchar</td>
    </tr>
    <tr>
      <td></td>
      <td>local_chegada</td>
      <td>varchar</td>
    </tr>
    <tr>
      <td></td>
      <td>data_hora_inicio</td>
      <td>timestamp</td>
    </tr>
    <tr>
      <td></td>
      <td>data_hora_fim</td>
      <td>timestamp</td>
    </tr>
    <tr>
      <td></td>
      <td>valor</td>
      <td>float</td>
    </tr>
    <tr>
      <td></td>
      <td>duracao</td>
      <td>time</td>
    </tr>
    <tr>
      <td></td>
      <td>distancia</td>
      <td>float</td>
    </tr>
    <tr>
      <td></td>
      <td>status</td>
      <td>varchar</td>
    </tr>
  </tbody>
</table>

***

<h3>Novos atributos</h3>
<UL>
  <LI>id: salva a instância do objeto modificado;</LI>
  <LI>history_change_reason: Armazena o motivo da mudança;</LI>
  <LI>history_type: Salva o tipo de alteração(create, update, delete);</LI>
  <LI>history_date: Salva o dia e a hora da alteração;</LI>
  <LI>id_history_user: salva o usuário que fez a alteração.</LI>
</UL>

<h2>Explicação</h2>
<p>O <i>django simple history</i> cria uma tabela(HistoricalCorrida) com cada atributo da tabela de referência e adiciona novos para salvar informações relevantes da mudança. Desta forma, sempre que um objeto da tabela for alterado, uma nova instância da tabela de histórico é criada, salvando os dados do objeto no momento da alteração e também os dados da operação.</p>