## Usando no seu projeto para consultar/gerar boletos:
1) Baixe o projeto com ``` npm i boleto-banco-brasil ```
2) Use a importação ``` const { createBoleto, findLastBoleto } = require('boleto-banco-brasil'); ``` para utilizar no seu projeto.
3) A função ``` createBoleto ``` irá criar um boleto novo.
4) A função ``` findLastBoleto ``` buscará o último boleto gerado.
5) Em cada função há parâmetros de configuração de conta. Use suas autenticações para sandbox ou para produção quando chamar as funções nos passos 3) e 4).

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