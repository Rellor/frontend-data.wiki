## Dag 1: 08/11/2021

### Standup/Checkout: Het ging goed vandaag met iedereen. Tom en ik lopen een beetje tegen react aan maar verder gaat het goed met het opzetten van het project bij iedereen.

### Wat heb ik gedaan?
- Github setup (wiki, README, branches)
- Svg onderzoek
- React setup
- Project opgezet

### Hoe is het gegaan?
Best goed, ben niet toegekomen aan het schrijven van code maar heb wel een hoop onderzoek kunnen doen. Ook staat mijn project en heb ik react opgezet!

### Stukje(s) code:
```
//Vandaag geen code...
```

## Dag 2: 09/11/2021

### Standup/Checkout: We waren met wat minder mensen vandaag. Een deel was ziek namelijk. Vandaag waren we druk geweest met de barchart die we hebben gekregen als voorbeeld.

### Wat heb ik gedaan?
Vandaag ben ik eerst bezig geweest met react en had ik daarin een cirkel gemaakt. Ik ben er alleen achter gekomen dat react leren wel veel extra werk is die ook later kan. Daarom ben ik van react afgestapt en ben ik begonnen met de bar chart opdracht. Hierin heb ik een eigen json ingeladen en op die data ook 2 verschillende data's gefilterd. 

### Hoe is het gegaan?
Eerst erg moeizaam met react maar toen ik daar vanaf gestapt was ging alles eigenlijk wel lekker. Ik vond het best leuk om mijn filtertjes proberen toe te voegen aan de chart :)

### Stukje(s) code:

```javascript
d3.selectAll('#filter-nl-only, #filter-us-only').on('change', function() {
//selecteer de id's filter-nl-only en filter-us-only en wanneer deze id's veranderen voer een functie uit
  const checkedus = d3.select('#filter-us-only').property('checked');
  const checkednl = d3.select('#filter-nl-only').property('checked');
//const die aangeeft dat de id's zijn aangeklikt
  if  (checkednl === true && checkedus === true){
    const filtered_data = data.filter((d) => d.location.city === 'Alkmaar' || d.location.city === 'Purmerend');
    update(filtered_data);
//wanneer beide checkboxen zijn aangevinkt filtert de data alleen maar op alkmaar en purmerend en zijn alleen die 2 te zien
  } else if (checkednl === true){
    const filtered_data = data.filter((d) => d.location.city === 'Alkmaar');
    update(filtered_data);
//wanneer nl gechecked is alleen maar alkmaar laten zien
  } else if (checkedus === true) {
    const filtered_data = data.filter((d) => d.location.city === 'Purmerend');
    update(filtered_data);
//wanneer us gechecked is alleen maar purmerend laten zien
  } else {
    update(data);
  }
//wanneer er niks gechecked is de normale data laten zien
```

## Dag 3: 10/11/2021

### Standup/Checkout:
Het gaat verrassend goed met iedereen. We zijn allemaal druk bezig met d3 en helpen elkaar waar nodig!

### Wat heb ik gedaan?
Vandaag had ik 2 taken. Het omdraaien van de bar chart en het maken van een wordcloud. Eerst ging de bar chart erg moeizaam omdat ik te erg bezig was met mijn oude code. Vervolgens kreeg ik de tip van robert om te kijken naar aparte code van een bar chart die omhoog gaat. Met hulp van een voorbeeld is het me ook toen gelukt om mijn data te laden in een bar chart die omhoog staat! Vervolgens ben ik verder gegaan met mijn eindopdracht. Dit gaat een wordcloud worden. Het was me gelukt om alle zinnen te laten zien. Vervolgens ging ik steeds een stapje verder door woorden te laten zien. En daarna door bepaalde woorden te filteren.

### Hoe is het gegaan?
Echt super goed! Ik ben een stuk verder gekomen dan ik had verwacht en de word cloud is perfect voor mijn idee!

### Stukje(s) code:
Dit is het aanmaken van de x en y as
```javascript
  // X axis
  var xscale = d3.scaleBand()
//aanmaken van de xscale var en daar d3.scaleBand() aan hangen met alle data hieronder
  .rangeRound([0, height])
  .paddingInner(0.1)
  .domain(new_data.map((d) => d.location.city));
//de svg een group geven en daar een transition en transform op zetten
  svg.append("g")
    .attr("transform", "translate(0," + height + ")")
    .call(d3.axisBottom(xscale))

  // Add Y axis
//d3.scaleLinear() maken voor de hoogte van de bars. Hierin geef je de breedte mee en vervolgend geef je met het domain de hoogte aan op basis van de temperatuur. Daarna call je deze als de yscale
  var yscale = d3.scaleLinear()
  .range([width, 0])
  .domain([0, d3.max(new_data, (d) => d.temperature)]);
  svg.append("g")
    .call(d3.axisLeft(yscale));
```

## Dag 4: 11/11/2021

### Standup/Checkout: We gaan allemaal wel oke vandaag. Alleen Randy liep tegen zijn databron aan. Deze was erg lastig om mee te werken. Verder was het voor iedereen een goede dag!

### Wat heb ik gedaan?
Vandaag begon ik met het opschonen van mijn mappen. Alles stond los en het was een beetje onoverzichtelijk. Vervolgens ben ik bezig geweest met het filteren van verschillende woorden en tekens uit de tekst. Ook heb ik bij alle woorden de hoofdletters weg gehaald. Vervolgens is het me met de hulp van robert gelukt om woorden groter/kleiner te maken op basis van de hoeveelheid dat de woorden voorkomen.

### Hoe is het gegaan?
Ging erg lekker. Vandaag een hoop voortgang gemaakt!

### Stukje(s) code:
filteren van data
```javascript
const wordsSeperate = myWords.split(" ");
  // maak wordsRemovedI aan waarin hij wordsSeperate pakt. Er een string van maakt. Vervolgens replace je ?!.0&123456789 met een leeg vakje en replace je die weer met een helemaal leeg vak. Daarna maak je weer een Array aan met split en filter je de plekken waar words leeg is;
  const wordsRemovedI = wordsSeperate.toString().replace(/["%?!.0&123456789"]/g, ' ').toLowerCase().replaceAll(' ', '').split(',').filter(word => !!word.length)

  // telt de hoevaak een woord langskomt
  const counts = {};
  wordsRemovedI.forEach(function (x) { counts[x] = (counts[x] || 0) + 1; });
  console.log(counts)

  // Het filteren van dubbelle woorden en deze houden. Vervolgens de rest verwijderen die niet dubbel is.
  // const toFindDuplicates = wordsRemovedI => wordsRemovedI.filter((item, index) => wordsRemovedI.indexOf(item) !== index)
  // const duplicateElementa = toFindDuplicates(wordsRemovedI);

  // Het filteren van dubbelle woorden en deze houden. Vervolgens deze woorden maar 1 keer laten zien.
  const toFindDuplicates2 = wordsRemovedI => wordsRemovedI.filter((item, index) => wordsRemovedI.indexOf(item) == index)
  const duplicateElementa2 = toFindDuplicates2(wordsRemovedI);
```
fontsize verschillend maken
```javascript
  const finalData = []

  wordsRemovedI.forEach(word => {
//voor elk word
    if(finalData.some(el => el.word === word)) {
      //dit is een loop die loopt wanneer el.word gelijk is aan word binnen wordsRemovedI
      finalData.find(el => {
         if(el.word === word) {
           console.log('test')
           el.amount = el.amount + 1
           //als el.word gelijk staat aan word dan zet je de amount van het element met een meer totdat er geen woord meer is. Hierdoor tel je hoeveel heer het woord er is
         }
      })
    } else {
      finalData.push({
        word: word,
        amount: 1
        //anders push je het woord gewoon door zonder te loopen en geef je de amount 1 mee
      })
    }

  })
```

## Dag 5: 12/11/2021

### Standup/Checkout: Vandaag was ik ziek

### Wat heb ik gedaan?
Ik was vandaag helaas ziek en heb daarom niet veel kunnen doen. Ben een beetje bezig geweest met github maar heb niet al te veel gedaan.

### Hoe is het gegaan?
Wat ik had gedaan was goed gelukt alleen ik hen vrij weinig gedaan helaas.

### Stukje(s) code:
```
//Vandaag geen stukje code...
```

## Dag 7: 15/11/2021

### Standup/Checkout: Iedereen doet z'n ding en het gaat lekker. Een aantal hebben al dingen die ze kunnen laten zien en het ziet er cool uit!

### Wat heb ik gedaan?
Vandaag stond helemaal in het thema van filters en checkboxen. Verder ben ik ook bezig geweest met de opmaak van mijn woorden. Ik heb het voor elkaar gekregen dat de kleur van een woord veranderd op basis van de hoeveelheid het woord voorkomt!

### Hoe is het gegaan?
Vandaag was erg lastig maar ging wel goed!

### Stukje(s) code:
```javascript
//color aanmaken met een range van 2 kleuren voor de kleur van de letters
  const color = d3.scaleLinear()
    .domain([1, 60])
    .range([ "black", "red"])
//geef een stijl element aan de group met color op basis van de woord grote
   .style("fill", function(d) {
    return color(d.size)
   })
```

## Dag 7: 16/11/2021

### Standup/Checkout: 
Vandaag ging het best goed met iedereen. Er waren wel wat dingen waar mensen tegenaan liepen dus daar gaan een aantal naar kijken!

### Wat heb ik gedaan?
Vandaag ben ik bezig geweest met het filteren van de data van mijn wordcloud en het updaten van mijn README / WIKI. Daar ben ik de hele dag mee bezig geweest.

### Hoe is het gegaan?
Het maken van het filter was niet goed gegaan. Ik ben niet echt verder gekomen helaas :( Verder ging het werken aan de README en de WIKI Wel goed. Daar ben ik een stuk verder gekomen dus dat is top!

### Stukje(s) code:
```
//Alle code die ik heb gebruikt doet het nog niet dus geen stukje code vandaag ):
```

## Dag 8: 17/11/2021

### Standup/Checkout: 
Opkomst was wat minder maar de mensen die er waren hadden veel voor elkaar kunnen krijgen!

### Wat heb ik gedaan?
Vandaag is het me met hulp van de docent gelukt om de filters aan de praat te krijgen! Ik kan nu data toevoegen en verwijderen met filters! Verder ben ik bezig geweest met het opschonen van mijn code en had ik even gekeken naar modules.

### Hoe is het gegaan?
Vandaag was een vermoeiende dag maar ik heb wel echt veel voor elkaar gekregen!

### Stukje(s) code:
```javascript
//In dit stukje zie je de if voor wanneer elke checkbox is aangevinkt. Vervolgens filtered de data bepaalde woorden en vervolgens word er een nieuwe layout gemaakt.
if  (checked1 === true && checked2 === true && checked3 === true){
  const filtered_data = finalData.filter((d) => d.amount === 1 || d.amount > 20)
   let layout = d3.layout.cloud()
     .size([width, height])
     .words(filtered_data.map((d) => { return {text: d.word, size: d.amount} }))
     .padding(2)
     .fontSize((d) => { return d.size })
     .on("end", update)
    layout.start()
}
```

## Dag 9: 18/11/2021

### Standup/Checkout: 
Niet veel mensen waren er vandaag...

### Wat heb ik gedaan?
Ik ben bezig geweest met mijn WIKI, README en mijn code. Voor de wiki ben ik gaan werken aan d3-force, peer reviews en het logboek. Verder heb ik de readme geupdate en ben ik mijn code gaan opschonen en had ik een begin gemaakt met d3-force

### Hoe is het gegaan?
Ging lekker! nog een hoop afgekregen vandaag

### Stukje(s) code:
Dit is van het voorbeeld van d3-force
```javascript
var simulation = d3.forceSimulation(nodes)
	.force('charge', d3.forceManyBody().strength(-2))
	.force('center', d3.forceCenter(width / 10, height / 10))
	.on('tick', ticked);
//simulation aanmaken

function updateNodes() {
	u = d3.select('.nodes')
		.selectAll('text')
		.data(nodes)
		.join('text')
		.text(function(d) {
			return d.name
		})
		.attr('x', function(d) {
			return d.x
		})
		.attr('y', function(d) {
			return d.y
		})
		.attr('dy', function(d) {
			return 5
		});
}

function ticked() {
	updateNodes()
}
//update function aanmaken en aanroepen
```