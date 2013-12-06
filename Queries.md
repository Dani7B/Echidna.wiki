# Community Mining

## Descrizione
Dato un dataset raw D che rappresenta una community di user di Twitter (costituito da una lista di utenti, relazioni following-follower, timeline degli utenti o stream generali), eseguire una serie di processi di arricchimento P(D) del dataset. Sul dataset risultante è possibile calcolare delle statistiche S e interrogare il dataset con query Q composte per ottenere viste di utenti (o tweets?) che rispondono ai criteri della query Q. 


## Esempi di dataset raw D di input (Community C)

* I follower di @nike
* I mentioner di @nike un un periodo di tempo
* Gli interessati allo sport


## Esempi di processi di arricchimento P(D)

Contenuti
* Checkin Foursquare
* Presenza di concetti (ad es. un brand) nei Tweet
* Presenza di concetti nel testo delle pagine linkate

Utenti
* Genere (M/F) degli autori dei Tweet
* Tipo di utente: Persona/Altro


## Esempi di statistiche S sulla community C

* Users più seguiti
* Hashtags più utilizzati
* Concetti (Brand) più citati
* Distribuzione geografica dei tweet
* Tweets con più retweets


## Esempi di query Q sull’intero dataset arricchito

La lista completa degli user della community che abbiano nominato un altro brand di footwear (adidas, reebok, asics) nell’ultimo mese e che seguano almeno uno tra gli account @x @y @z.   
La lista dei primi 100 user (per un criterio di centralità) che hanno fatto un checkin in un negozio nike e che risiedono a Roma.   
La lista dei top 10 user per following dalla mia community, che seguano anche almeno un altro brand di footwear (adidas, reebok, asics) e che abbiano fatto un checkin o un tweet in Italia.   
Lista di utenti che hanno citato un elenco di account [@x, @y] e che hanno scritto almeno N tweet in una zona specifica di Roma.   
I top 10 utenti (filtrando solo i M, F o “persone”) che sono seguiti dai followers di @x. 


## Esempi di parametri delle query Q

location del tweet / checkin (bounding box, ..)
collezioni di account (musicisti, brand competitor)
collezioni di concetti (brand group, genere musicale)
features del profilo di un account (sesso, geo-location, interessi, abitudini di consumo, ..)


## References

Lambda Architecture ([Big Data - Nathan Marz and James Warren](http://www.manning.com/marz/))

### “Only Append” Storage (Batch Layer)
Used to store “facts” and successive enrichments and metadata about facts. 
e.g. following, followers, tweets, expanded urls, user gender, concepts found in tweets, 
JSON stored in HDFS (see also Hive, HBase)

### Batch Computation
MapReduce jobs running on “facts”: used to populate Indexed Views
APIs: MapReduce, Pig, Cascading, Scalding, HiveQL, Crunch etc... 

### Indexed Views (Serving Layer)
Used to store results of batch computation, efficient for random reads
Document Store: ElasticSearch, MongoDB, HBase, etc... 
Graph Database: Neo4j, Titan, etc... 

### DSL
A DSL to let a domain expert query the Graph Database and/or the Indexed Views