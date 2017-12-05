1. Abstract:
Il progetto Comic-san si propone di modellare una base di dati di una fumetteria.
All’interno della fumetteria oltre ai fumetti o manga verranno venduti anche modellini e action figure appartenenti a varie serie. Si vuole registrare uno storico delle vendite dei vari prodotti comprati dai clienti. Qualsiasi prodotto puo’ essere prenotato da uno o piu clienti identificati da una tessera personale. Si vuole tenere conto anche della casa editrice(o marca) di ogni prodotto in modo da poter attuare sconti specifici su tale casa editrice.  
2. Entita:
Prodotto->modellino,volume->fumetto,manga,altro
Persone->cliente
Fornitore->Casa editrice/marca
Tessera->base,intermedia,premium
Autore
Serie

Si vuole realizzare una base di dati per gestire una fumetteria
I prodotti vengono registrati nell'entità Prodotto la quale tiene traccia di tutti i prodotti acquistabili all'interno della fumetteria.I prodotti possono essere presenti nel negozio oppure prenotabili e sono caratterizzati dai seguenti attributi:
1. Codice
2. Fornitore
3. Prezzo
4. Serie
5. Disponibilità
6. Condizione //cosa sarebbe condizione ???
7. Saga

I prodotti si distinguono in Volumi con gli attributi autore e edizione (a loro volta suddivisi in Manga con l'attributo numero, Fumetti con l'attributo numero o Altro) e Modellini con l'attributo dimensione.
Ogni prodotto viene fornito dall'azienda che lo produce la quale poi potrà indurre degli sconti sui suoi prodotti. Gli attributi del fornitore sono:
1. Codice
2. Nome
3. Mail
4. Numero Telefonico

I prodotti possono essere acquistati o prenotati dai Clienti i quali sono caratterizzati da:
1. Codice Fiscale
2. Codice Tessera
3. Nome
4. Cognome
5. Mail
6. Numero Telefonico

Ad ogni Cliente corrisponde una Tessera con gli attributi: 
1. Codice
2. Tipo

Ogni Prodotto ha una Serie da cui proviene (Manga,serie animata,serie tv, ecc.) distinta da:
1. Codice
2. Nome
3. Tipo

Nei Volumi si vogliono distinguere inoltre i compositori che verranno rappresentati dall'entita Autore con i seguenti attributi:
1. Codice
2. Nome 
3. Cognome
4. Nazionalita // a che serve la nazionalità dell'autore ???

I vari prodotti hanno un Fornitore che rappresenta la marca per i modellini e la casa editrice per i volumi.Tale entita' e' definita da:
1. Codice
2. Nome
3. Email
4. Numero Telefonico
5. Indirizzo