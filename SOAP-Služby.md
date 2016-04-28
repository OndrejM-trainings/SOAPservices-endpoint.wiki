# http://bit.ly/ondrejm-ws

Prezentácia: [Intro k SOAP službám](../01 SOAP.odp)

## Endpoint
Github pre WS endpoint (server): https://github.com/OndrejM-trainings/SOAPservices-endpoint

### Cvičenia

1. Vytvoriť WS endpoint
  - jedna metóda String hello(String param)
  - vráti "Hello" + param
1. Vytvoriť / upraviť WS endpoint
  - metódy hello(), goodBye() a getNumberOfGreetings()
  - ukladá počet pozdravov do service
  - getNumberOfGreetings vráti počet pozdravení
  - uchovanie stavu (singleton, v prípade HTTP môže byť session)


## Klient

Github pre WS klienta: https://github.com/OndrejM-trainings/SOAPservices-client

JAXWS maven plugin: https://jax-ws-commons.java.net/jaxws-maven-plugin/wsimport-mojo.html

### Cvičenia
