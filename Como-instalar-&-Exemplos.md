## Como usar
Instancie a classe Client:
```
const bbClient = new Client({
  BB_API_KEY: '0000000000111111111133333333335555555555',
  BB_BASIC_CREDENTIALS: 'Basic key',
  BB_CONVENIO: '1234567',
  BB_WALLET: '00',
  BB_WALLET_VARIATION: '11',
  BB_AGENCIA: '222',
  BB_CONTA: '987654',
  ENVIRONMENT: 'dev'
});
```

Tenha atenção em colocar corretamente suas credênciais da sua conta do Banco do Brasil.

Observe o parâmetro ``` ENVIRONMENT ```. Ele serve para você informar se quer usar o sandbox da API do Banco do Brasil ou o ambiente de produção. Use ``` dev ``` para sandbox e ``` prod ``` para produção.

Para fazer uma busca do último boleto gerado use ``` bbClient.SearchLastPurchase().then(response => console.log(response)); ```.

E para criar um boleto a partir do último gerado, use 
```
bbClient.CreatePurchase({
  customerAddress: 'Mocambinho',
  customerCity: 'Teresina',
  customerCPF: '96050176876',
  customerName: 'Filipe A. Sampaio',
  customerNeighborhood: 'Avenida Santa joana Darq',
  customerStateCode: 'PI',
  customerZipCode: '77458000',
  purchaseValue: '1200'
}).then(response => console.log(response));
```