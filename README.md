# Network Tools

Calculadora de sub-redes IPv4 e IPv6 em português. Os cálculos são feitos no navegador, sem enviar os endereços informados a um servidor.

[Abrir a calculadora](https://guilhermeprestes.github.io/network-tools/)

## Como usar

Abra o arquivo `index.html` no navegador ou acesse o site. Não há dependências para instalar.

1. Selecione IPv4 ou IPv6.
2. Digite um endereço com prefixo, como `10.0.0.10/27`, e clique em **Calcular**.
3. Consulte o intervalo e a sequência de blocos. Nesse exemplo, o primeiro bloco é `10.0.0.0/27` e o próximo é `10.0.0.32/27`.
4. Para subdividir o bloco atual, escolha um prefixo maior em **Exibição**.

No IPv4, a calculadora usa as classes tradicionais A, B e C para limitar os prefixos mínimos a /8, /16 e /24. Essa é uma escolha da ferramenta. O IPv6 aceita de /0 a /128.
