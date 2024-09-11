<h1>Padrão Singleton</h1>

<p>O padrão de projeto Singleton é aplicado na criação da instância do axios, utilizando apenas uma instância da classe do axios e fornecendo um ponto global de acesso a essa instância. Dessa forma, qualquer parte do código que precise fazer requisições HTTP pode importar api e usar a mesma instância, mantendo a configuração consistente em todo o aplicativo.</p>

```TypeScript
import axios from "axios";

const BASE_URL =  "http://192.168.0.9:8000/api/"

export const api = axios.create({
    baseURL: BASE_URL
});
```

<h1>Padrão Observer</h1>