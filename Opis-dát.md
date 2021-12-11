K dispozícii máme dáta z [Freebase](https://developers.google.com/freebase), ktoré sú uložené ako RDF vo formáte N-Triple. Každý riadok dát obsahuje trojicu:

`<subject>  <predicate>  <object> .`

Kde _subject _predstavuje identifikátor objektu, _predicate _predstavuje vlastnosť (informácia o type údaju) a _object _môže obsahovať identifikátor iného objektu alebo hodnotu. Každý záznam je oddelený bodkou (.) a novým riadkom.

Príklad dát:

`<http://rdf.freebase.com/ns/g.11b67rgy72>	<http://rdf.freebase.com/ns/type.object.key>	"/authority/musicbrainz/d02febe6-db47-4df4-b5b0-6377792a7b59"	.
<http://rdf.freebase.com/ns/g.11b67rgy72>	<http://rdf.freebase.com/ns/music.recording.length>	"173.306"	.
<http://rdf.freebase.com/ns/g.11b67rgy72>	<http://rdf.freebase.com/ns/type.object.type>	<http://rdf.freebase.com/ns/base.type_ontology.non_agent>	.
<http://rdf.freebase.com/ns/g.11b67rgy72>	<http://rdf.freebase.com/ns/common.topic.topic_equivalent_webpage>	<http://musicbrainz.org/recording/d02febe6-db47-4df4-b5b0-6377792a7b59>	.
<http://rdf.freebase.com/ns/g.11b67rgy72>	<http://rdf.freebase.com/ns/type.object.type>	<http://rdf.freebase.com/ns/music.recording>	.
<http://rdf.freebase.com/ns/g.11b67rgy72>	<http://rdf.freebase.com/ns/music.recording.tracks>	<http://rdf.freebase.com/ns/g.11bv1pgkqq>	.
<http://rdf.freebase.com/ns/g.11b67rgy72>	<http://rdf.freebase.com/key/authority.musicbrainz>	"c78d9caf-7a89-45b9-a348-b50fcebda312"	.
<http://rdf.freebase.com/ns/g.11b67rgy72>	<http://rdf.freebase.com/ns/type.object.key>	"/authority/musicbrainz/c78d9caf-7a89-45b9-a348-b50fcebda312"	.
<http://rdf.freebase.com/ns/g.11b67rgy72>	<http://rdf.freebase.com/ns/type.object.name>	"(They Long to Be) Close to You"@en	.`