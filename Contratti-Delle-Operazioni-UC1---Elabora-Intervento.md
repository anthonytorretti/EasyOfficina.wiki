# C01: nuovoIntervento

**Operazione** nuovoIntervento(veicolo)

**Riferimenti** casi d'uso: Elabora Intervento

**Precondizioni** l'utente Addetto Vendite deve essere loggato nel sistema

**Postcondizioni:**
           
              * L'istanza i di intervento è stata creata (creazione di istanza)
              * L'istanza i viene associata al veicolo (associazione formata)
              * Gli attributi di i sono stati inizializzati (modifica di attributi)
              
              
# C02: ricercaItem

**Operazione** ricercaItem(filtriDiRicerca)

**Riferimenti** casi d'uso: Elabora Intervento

**Precondizioni** nessuna

**Postcondizioni:**  è stato restiuito in output il codice dell'item se presente
              
# C03: aggiungiItem

**Operazione** aggiungiItem(codiceItem,quantita)

**Riferimenti** casi d'uso: Elabora Intervento

**Precondizioni** 

              * è stato inizializzato un nuovo intervento 
              * si è in possesso di un codiceItem ottenuto tramite ricerca 

**Postcondizioni:**
           
              * Un istanza ri di rigaIntervento è stata creata (creazione di istanza)
              * L'istanza ri è stata associata all'Intervento corrente (associazione formata)
              * ri.quantita è diventata quantita (attributo modificato)
              * viene aggiornata la quantità  in magazzino di item relativi a codiceItem (attributo modificato)