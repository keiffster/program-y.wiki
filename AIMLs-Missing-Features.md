AIML is a great language for development of Chat Bots, but it's not complete and beyond 2.0 its needs a number of features adding to the core langauge to allow it to meet the growing needs of Chat Bot development. Some required features have been added to Program-Y during development but will be listed here in the wider discussion of AIML 2.x evolution

## Persistent RDF
The RDF tags addtriple and deletetriple do not have the 'f' equivalent of learn, namely learnf, which if used write the AIML XMl to a file which can be loaded as part of the core grammar at next restart. We need to look at adding addtriplef and deletetriplef which provide a way to persist new RDF facts within the internal RDF data store.

## Improved RDF Query
Currently the RDF implementation ( also known as triples ) only supports the AND'ing of chained queries. So the only types of queries are X and Y, NOT X and NOT Y  or Not X AND Y. There is also no support for nested queries. We should look to include both an OR and NOT operators and nested query support so that developers have access to full Boolean logic when querying facts
```xml
    <select>
        <and>
           <q><subj></subj><pred></pred><obj></obj>
           <q><subj></subj><pred></pred><obj></obj>
        </and>
    </select>

    <select>
        <or>
           <q><subj></subj><pred></pred><obj></obj>
           <q><subj></subj><pred></pred><obj></obj>
        </or>
    </select>

    <select>
        <and>
           <q><subj></subj><pred></pred><obj></obj>
            <or>
               <q><subj></subj><pred></pred><obj></obj>
               <q><subj></subj><pred></pred><obj></obj>
            </or>
        </and>
    </select>

```

## Dynamic Maps, Sets
As bot development grows the size of sets and maps can grow considerably, for performance these are all held in memory. Ideally, sets and maps instead need to have an option to reference an external data source. The data source can then test for ownership or mapping, consuming significantly less memory.

## Dynamic Variables
Personally, I don't believe you have to do everything in AIML. The calculation of the value of a variable can and should be offloaded to external systems if and when required. From something as simple as calculating the square root of a number to such things as date/time conversions across timezones, or the lookup of a value that has a temporal element so that it changes over time. Dynamic vars could easily be added that reference an internal notation that can then call system code to calculate the value