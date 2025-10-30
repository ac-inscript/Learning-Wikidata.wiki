## Get started
The next steps are the following:
1. Create a new account: https://auth.wikimedia.org/wikidatawiki/wiki/Special:CreateAccount?useformat=desktop&usesul3=1%C2%A2ralauthLoginToken=3bd4a84af90943527477e13a18bab57c
2. Add a babel (or the languages the user is confident with so to clarify in which language the edits are to be made): https://en.wikipedia.org/wiki/Wikipedia:Babel#Instructions
3. Start editing with "create a new item" to put oneself to the test: https://www.wikidata.org/wiki/Special:NewItem

## The editing
There are two tipes of editing, one is the manual editing and the other is the masss editing. The first is done directly via the Wikidata interface, allowing for precise, context-aware contributions. Editors can verify sources, correct details, and add nuanced data. Though slower than automated methods, it ensures semantic accuracy and reflects Wikidata’s collaborative and human-centered approach. The latter refers to large-scale data updates using tools like QuickStatements, OpenRefine, or bots. It enables fast and consistent integration of datasets across many items, supporting institutional and research projects. This method boosts efficiency but requires strict adherence to data models and community guidelines to maintain quality and avoid duplication.

## How's data structured?
Though not strictly necessary to the basic knowledge of editing, I argue that it is still important to know how the data we want to add into the database are to be stored. To understand this, we need to take a step back. The data is structured in triples following the Resource Descriptive Framework (RDF). So, as we all speak a language with a subject, a predicate and an object, we must consider this structure as a proper grammar connection. Moreover, the links between those nodes are logical, that is I cannot say anything that contradicts the logical rules (otherwise I would violate the contraints, as will be discussed later on). For instance, as one cannot say "The color of the river is mother" - obviously the interlocutor would expect to hear a color and not a family member, a database will exclude this statement as logical.

<img width="630" height="327" alt="Wikidata Editing" src="https://github.com/user-attachments/assets/9227e4ff-c48e-4441-85b5-4257efef0dde" />

## How's this working in Wikidata?
At this point, it is easy to understand that the word "river" we used in teh previous example alone does not constitute a readable element of the statement for the machine, but only for the human brain. That word must correspond to a machine-readable code. First, we call item the part of the statement that has thw roleof subject, then property the predicate and value the object (that is in other circumstances an item in turn). Second, in Wikidata a unique identifier is given to both items and properties, respectively a Q+number and a P+number IDs. Let us now make a sentence machine-readable in Wikidata: Charles Dickens is friend of Elizabeth Gaskell.

<img width="1004" height="392" alt="immagine" src="https://github.com/user-attachments/assets/cfd1367d-6f64-4879-a7cd-93c5f1b88cb8" />

So every item in Wikidata has or will have an ID, that is if an item can't be found it's patiently waiting for someone to add it.  
When we look for an item in Wikidata (I'd rather say item than word for personal nouns and so forth are included), i.e. J. R. R. Tolkien not only may we find a proper description, but also aliases (in this case, other names he might be known and browsed with, such as nicknames), translations, and all the statement we talked about. One of the statement we find connected to this item is "Tolkien was born in Bloemfontein". This is how it appears to human readers:

<img width="1251" height="247" alt="immagine" src="https://github.com/user-attachments/assets/8b912115-4f08-40ed-9eae-24e84d210d10" />

Thus, the writer is the actual subject of the statement (read by the machine as Q892), then the "place of birth" (P19) serves as predicate/property, and finally Bloemfontein (Q37701) serves as object/value. We can add more information to this statement (just as in a natural languace speech one can add more predicates and objects connected to a single subject). And in the same way, we can add in this very statement some references (that make the data more scientific to the community, as it can be verified), or dates and so forth.

## Let's edit!
Here is a recorded tutorial on how to add an item properly. This is all part of the manual editing.

[Creating an item.zip](https://github.com/user-attachments/files/22928571/Creating.an.item.zip)

As shown, the user can add statements as desidered, including every field of knowledge. The user will then understand the impact Wikidata can have in those disciplines that extend their borders to other fields of research, as Epigraphy itself is about paleography, geology, archeology, history, prosopography and so forth. Had a property not been created yet, the procedure to add it would be more intricated than the item cration. One should "ask" the comunity to add it, and the few ones that are in charge of taking action will then add it (it sometimes take a bit of time, but the good news is that we don't add properties as often as we create items). The user may wonder the reason of such a difference in procedures. The keyword is "coherence". Let us imagine creating a new property stating that one "is friend" of another. There are many types of friendship (and the concept has certainly changed over time), so one could state that "Charles Dickens was friend of Elizabeth Gaskell". Then, a a second user might have coded some of Dickens' relationships not as "friend to" as "significant person to". Finally a third user may want to query these data and investigate the relationships that Dickens had with others and it would be difficult to add evry type of relantionship in it. So what to do? We use the more general one (significant person) and then add as a qualifier the type of it (friend, lover).  
For those familiar to grammar syntax: while speaking, it is far better (and understandable) to add synonyms of objects rather than to add multiple verbs connected to a single object.