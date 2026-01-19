# Kako pustiti aplikaciju u pogon?

Naš tim pobrinuo se da proces puštanja aplikacije Stipendify u pogon bude što jednostavniji. Potrebni alati su git i docker, a koraci za puštanje u pogon su sljedeći:

### Kloniraj repositorij
```
git clone https://github.com/karloks2005/stipendify.git
```

### Postavi se u 'stipendify' mapu (root folder)
```
cd stipendify
```

### Pokreni aplikaciju pomoću docker alata
```
sudo docker compose up -d --build
```

## Bitno!

 

## Development
U slučaju pokretanja u svrhe daljnjeg razvoja, nakon pokretanja gore navedene docker instrukcije korisnik može pokrenut frontend dio aplikacije zasebno od kontejnera kako bi vidio izmjene u korisničkom sučelju u stvarnom vremenu. Za to koristi komandu:

```
PORT=8887 REACT_APP_BACKEND_URL=http://localhost:7888 npm start
```
Dio komande ``PORT=<port>`` predstavlja na kojem portu će se pokrenuti frontend dio aplikacije, a ``REACT_APP_BACKEND_URL=localhost:7888`` postavlja varijablu okruženja ``REACT_APP_BACKEND_URL`` na URL od backend dijela aplikacije (koji je prijašnje pokrenut putem docker instrukcije). Dalje, ``npm start`` predstavlja standardnu instrukciju pokretanja aplikacije unutar razvojnog okvira React.

