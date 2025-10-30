## How to interact with the machine?
Let us now understand how these data are to be retrieved once they've been put into the databased. We use the verb 'query' because that's what indeed we are tryong to do: ask the machine something about data it already has. We could ask for a special visualization: let us imagine putting all the English authors lived in a certain time period. If we want to investigate how many of them died in a certain year or married in their thirties, doing it manually on our own would be a too time-consuming task. And that's where the machine comes to our aid. We can ask it to do this task in a few seconds, exploring how many authors one can think of (obviously, the more data we query the more time the machine will take to give a certain result). Moreover, we could then visualize the answer in many ways, as genealogical trees, timelines, tables, graphs and charts and so one. The great scientific potential speaks for itself. But how are we to speak to a machine? We need to use a ceertain language code, called SPARQL (pronounced like _sparkle_) and use a specific tool for the querying, the [Wikidata Query Service](https://query.wikidata.org/). An explanation on how to use it follows.  
As an example, let us ask the database a simple question: “How many writers have the name Charles?” expressed in RDF and SPARQL. A SPARQL query always includes some basic components — here we will use the most common ones: SELECT and WHERE. SELECT specifies the variables we want to retrieve, each preceded by a question mark. For example:
`SELECT ?person`
Although our natural-language question uses a plural (“writers”), in SPARQL the variable name is singular; the machine will automatically return all matching instances.
Next comes the WHERE section, where we define what each variable represents and the conditions it must meet. In our case, ?person must have two properties: “occupation: writer” and “given name: Charles.”
```
SELECT ?person
WHERE {
  ?person wdt:P106 wd:Q36180.
  ?person wdt:P735 wd:Q2958359.
}
```
Each statement follows the subject–predicate–object (SVO) structure, which in SPARQL is not reversible: the first element is always the subject, followed by a property (introduced by the prefix wdt:), and finally by an object (introduced by wd:).
If we instead wanted to know where Goethe died, the subject would be known and the object unknown, so the query would reverse the variable position:
```
SELECT ?placeOfDeath WHERE {
  wd:Q5879 wdt:P20 ?placeOfDeath.
}
```
To make the results more readable, we can ask for human labels (not just IDs) by adding ?personLabel to the SELECT clause and a service line specifying the preferred language.
```
SELECT ?person ?personLabel
WHERE {
  ?person wdt:P106 wd:Q36180.
  ?person wdt:P735 wd:Q2958359.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE]". }
}
```
By default, [AUTO_LANGUAGE] retrieves results in the user interface language (e.g., Italian if the WDQS interface is in Italian). You can also specify another language directly, such as "en".
`SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }`  
This final query returns 1,807 results, taking slightly longer to execute than the simpler version without labels.

## Let's query!
Let us now explore some examples on how to query certain types of data. First we will consider a very basic query, then, as soon as we need other details to be investigated, we will add some more pieces of information to our query such as time periods and coordinates.  
Before stepping into the querying process, I shall make some remarks. Presently, Wikidata is not meant to be used as a search engine in the most general sense. I have tried myself to investigate banal things such as how many Archbishops of Canterbury have been or how many women were accused of witchcraft in certain countries. It is hard to obtain a result that approximates reality. The reason why is that we all think in many different ways and some items, properties or values may have been identified in different ways: some individuals ‘hold the position’ of archbishop, others have this role connected in Wikidata to property “occupation”, and still others are just Archbishops with a qualifier ‘Canterbury’. My recomendation would be then to use a good search engine for questions we don't know how to formulate (queries that can't be build without adding an infinite number of specifications). First, it seems to be better to know a project we want to investigate (there are plenty of them!) before querying Wikidata (some information might not have been stored yet), then see how the data set was built and which properties/items/values were used to describe the data. A research question about the witchcraft of whatever country could be well answered by the [WikiProject Scotland's Accused Witches](https://www.wikidata.org/wiki/Wikidata:WikiProject_Scotland%27s_Accused_Witches/Queries) (and notice, some of these broad projects come with a query suggestions page too).  
In other words, Wikidata is meant for researchers, and it is assumed that a researcher knows the 'domain' of the question.

1. https://w.wiki/FiWQ
2. https://w.wiki/FiWb
3. https://w.wiki/FiWi / https://w.wiki/FiWk
4. https://w.wiki/FiXD
5. https://w.wiki/FiYE
