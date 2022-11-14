## Usando no seu projeto para consultar/gerar boletos:
1) Baixe o projeto com ``` npm i boleto-banco-brasil ```
2) Use a importação ``` const { createBoleto, findLastBoleto } = require('boleto-banco-brasil'); ``` para utilizar no seu projeto.
3) A função ``` createBoleto ``` irá criar um boleto novo.
4) A função ``` findLastBoleto ``` buscará o último boleto gerado.
5) Em cada função há parâmetros de configuração de conta. Use suas autenticações para sandbox ou para produção quando chamar as funções nos passos 3) e 4).

Na função ``` createBoleto ``` exige os seguintes parâmetros:
```js
environment: IEnvironment; // 'dev' para sandbox e 'prod' para produção
BB_API_KEY: string;
BB_BASIC_CREDENTIALS: string;
BB_CONVENIO: string;
BB_WALLET: string;
BB_WALLET_VARIATION: string;
BB_AGENCIA: string;
BB_CONTA: string;
BB_OAUTH_URL: string;
BB_API_URL: string;
BB_APP_KEY: string;
nomeComprador: string;
cpfComprador: string;
cepCliente: string;
enderecoComprador: string;
bairroComprador: string;
cidadeComprador: string;
estadoComprador: string;
total: number;
```

Na função ``` findLastBoleto ``` exige os seguintes parâmetros:

```js
BB_AGENCIA: string;
BB_API_KEY: string;
BB_BASIC_CREDENTIALS: string;
BB_CONTA: string;
BB_OAUTH_URL: string;
BB_API_URL: string;
BB_APP_KEY: string;
```

## Exemplo:

```js
const { createBoleto } = require('boleto-banco-brasil');

const test = createBoleto(
  'dev',
  '1111111111222222222233333333334444444444',
  'Basic token',
  '1234567',
  '12',
  '34',
  '321',
  'https://api.hm.bb.com.br/cobrancas/v2',
  'gw-dev-app-key',
  '123456',
  'https://oauth.sandbox.bb.com.br/oauth/token',
  'Mocambinho',
  '77458000',
  'Teresina',
  '96050176876',
  'Avenida Jusipio Lustosa',
  'PI',
  'Filipe A. Sampaio',
  1000
);

console.log(test);
```