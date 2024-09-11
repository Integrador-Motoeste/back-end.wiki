<h1>Padrão Singleton</h1>

<p>O padrão de projeto Singleton é aplicado na criação da instância do <code>axios</code>, utilizando apenas uma instância da classe do axios e fornecendo um ponto global de acesso a essa instância. Dessa forma, qualquer parte do código que precise fazer requisições HTTP pode importar api e usar a mesma instância, mantendo a configuração consistente em todo o aplicativo.</p>

```TypeScript
import axios from "axios";

const BASE_URL =  "http://192.168.0.9:8000/api/"

export const api = axios.create({
    baseURL: BASE_URL
});
```

<h1>Padrão Observer</h1>
<p>O padrão de projeto Observer é aplicado na lógica de solicitação de corridas, onde a função <code>request_ride</code> atua como sujeito, e os motoristas próximos (pilots) são os observadores. O código identifica motoristas dentro de um raio de 5 km e envia notificações de novas corridas para eles, permitindo que esses motoristas observem eventos de solicitação de corrida. Assim, o padrão Observer garante que os motoristas interessados sejam automaticamente notificados de novos eventos de forma eficiente e distribuída, sem necessidade de uma consulta direta contínua.</p>

```Python
async def request_ride(self, event):
        passenger_id = event['passenger_id']
        origin = event['origin']
        destination = event['destination']
        info = event['info']

        passenger_point = (origin['latitude'], origin['longitude'])
        nearby_pilots = []

        for pilot_id, pilot_coords in self.pilots.items():
            if pilot_coords:
                pilot_point = (pilot_coords['latitude'], pilot_coords['longitude'])
                distance = geodesic(passenger_point, pilot_point).km
                if distance <= 5:
                    nearby_pilots.append(pilot_id)

        for pilot_id in nearby_pilots:
            await self.channel_layer.group_send(
                str(pilot_id),
                {
                    'type': 'ride_request',
                    'passenger_id': passenger_id,
                    'origin': origin,
                    'destination': destination,
                    'info': info
                }
            )
```