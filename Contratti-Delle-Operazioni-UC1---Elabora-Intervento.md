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

              * E' stato inizializzato un nuovo intervento 
              * Si è in possesso di un codiceItem ottenuto tramite ricerca 

**Postcondizioni:**
           
              * Un istanza ri di rigaIntervento è stata creata (creazione di istanza)
              * L'istanza ri è stata associata all'Intervento corrente (associazione formata)
              * ri.quantita è diventata quantita (attributo modificato)
              * viene aggiornato l'attributo i.ammontare 
              * viene aggiornata la quantità  in magazzino di item relativi a codiceItem (attributo modificato)

# C04: fineIntervento

**Operazione** fineIntervento()

**Riferimenti** casi d'uso: Elabora Intervento

**Precondizioni** 

               * è stata creata un istanza i di intervento
               * è stata creata almeno un istanza ri di rigaIntervento associata ad i

**Postcondizioni:**  

                * l'attributo i.completato è diventato true

# C05: ricercaIntervento

**Operazione** ricercaIntervento(filtriRicerca)

**Riferimenti** casi d'uso: Elabora Intervento

**Precondizioni** nessuna 

**Postcondizioni:**  è stato restiuito in output il codice dell'intervento se presente

# C06: effettuaPagamento

**Operazione** effettuaPagamento(codiceIntervento)

**Riferimenti** casi d'uso: Gestione Pagamento

**Precondizioni** 
           
               * Si è in possesso di un codiceIntervento ottenuto tramite ricerca 
               * l'istanza i di intervento avente codiceIntervento=i.codiceIntervento risulta completata
               
**Postcondizioni:**  

               * E' stata creata un istanza p di pagamento (creazione di istanza)
               * L'istanza p è stata associata all'intervento corrente (associazione formata)
               * Gli attributi di p sono stati inizializzati (modifica di attributi)
               * l'attributo i.codicePagamento viene sostituito da p.codicePagamento (modifica attributi) 