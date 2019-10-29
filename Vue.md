# Proces
Op deze pagina kun je het proces van Vue.js zien. De struikel blokken die ik heb gehad en wat ik geprobeerd heb.

## Proces
### Week 1
1. Eerst heb ik twee componenten aangemaakt "TheData.vue" en "HelloWorld.vue".
2. Vervolgens heb ik de data uit de database (SPARQL) proberen te halen via het hulp bestand door gewoon een aantal stukken code te kopiëren en te plakken (Met hulp van mijn studiegenoten). Hieronder is de code te zien die een array aan titels m.b.t. maskers laat zien in de console.
```
export default {
    components: {
        HelloWorld
    },
    data () {
        return {
          title: "Maskers van Toen",
          results: []
        }
    },

    // FETCH THE DATA
    mounted () {
    const url = "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-14/sparql"

    //Note that the query is wrapped in es6 template strings to allow for easy copy pasting
    const query = `
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX dc: <http://purl.org/dc/elements/1.1/>
    PREFIX dct: <http://purl.org/dc/terms/>
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    PREFIX edm: <http://www.europeana.eu/schemas/edm/>
    PREFIX foaf: <http://xmlns.com/foaf/0.1/>
    SELECT * WHERE {
        ?cho dc:title ?title .
        OPTIONAL { ?cho dc:description ?desc .}
        FILTER (CONTAINS (?title, "maskers") OR
                CONTAINS (?title, "mask")
        )
    } LIMIT 50
    `

    this.runQuery(url, query)
    },
    methods :{
        runQuery(url, query) {
            fetch(url)

            fetch(url+"?query="+ encodeURIComponent(query) +"&format=json")
            .then(res => res.json())
            .then(json => {
                this.results = json.results.bindings;
                var results = this.results;

            })
        }
    }
}
```
3. Nu de titels worden uit SPARQL worden gehaald en deze in de console te zien zijn ga ik als eerst de titels proberen te tonen op mijn home pagina.
4. Om de data te kunnen tonen via Vue.js heb ik de regel code hieronder toegevoegd. Door wat te google'en kwam eruit om data te kunnen tonen [via deze website](https://alligator.io/vuejs/iterating-v-for/).
```
<li v-for="item in results">
    {{ item.title.value }}
</li>
```
5. Om de afbeeldingen als achtergrond afbeelding in te laden heb ik in SPARQL dit stukje code toegevoegd: ```?cho edm:isShownBy ?img .``` en om het te laten werken in Vue.js heb ik dit gevonden om het te laten werken: https://stackoverflow.com/questions/35242272/vue-js-data-bind-style-backgroundimage-not-working
### Week 2
Herfstvakantie.
### Week 3
6. Nu ik alle data heb opgehaald is de Styling en HTML opbouw mijn volgende stap.
7. 29 oktober heb ik gewerkt aan een add class on click functie die ik hier gevonden heb: https://stackoverflow.com/questions/42971081/use-arrow-function-in-vue-computed-does-not-work . Deze functionaliteit heb ik toegepast om on click een container naar links te verplaatsen en de gebruiker door te laten scrollen.