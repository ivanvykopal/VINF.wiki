## Spracovanie na jednom počítači s využitím vlastného indexu

Zdrojový kód sa nachádza v adresári Single node.

Pre spustenie parsera je potrebné:

* Python verzia 3.7 alebo vyššia
* Knižnica jsonpickle
* V constants.py zadefinovať cestu k dátam v konštante: FREEBASE_DATA

Následne je možné spustiť parser príkazom **python freebase_parser.py**

Pre indexovanie je potrebné:

* Python verzia 3.7 alebo vyššia
* Knižnica jsonpickle a pandas

Následne je možné spustiť indexovanie príkazom **python indexer.py**

Pre vyhľadávanie je potrebné:

* Python verzia 3.7 alebo vyššia
* Knižnica jsonpickle

Následne je možné spustiť vyhľadávanie príkazom **python main.py**

## Spracovanie na clustri

Zdrojový kód sa nachádza v adresári Spark parser.

Pre spustenie na clustri boli využité:

* Python verzia 2.7.17
*Spark verzia 2.4.3

Samotná syntax príkazu vyzerá nasledovne:

`spark-submit --master <master> --executor-memory <velkost> --py-files help.zip app.py <input_file> <output> <spark_executor_uri>`

* help.zip - obsahuje pomocné .py súbory potrebné pre spustenie
* app.py - samotná aplikácia, ktorá beží na Spark-u
* input_file - vstupný súbor
* output - výstupný folder
* spark_executor_uri - potrebný pre cluster

## Indexovanie

Zdrojový kód sa nachádza v adresári PyLucene.

Pre indexovanie je potrebný docker a vytvorenie image prostredníctvom príkazu: **docker pull coady/pylucene:latest** a následne vytvoriť container, v ktorom budeme pracovať.

Z adresára PyLucene je potrebné všetky súbory skopírovať do containera na dockeri, pričom tento adresár obsahuje script pre indexovanie, vyhľadávanie a do adresára vykopal, je potrebné nahrať dáta vyextrahované z freebase.

Spustenie indexovania: **python indexer.py**

Spustenie vyhľadávania: **python searcher.py**

Vyhľadávač podporuje syntax dopytov určených pre Lucene, t.j. vieme vyhľadávať v jednotlivých fieldoch, vieme pracovať s AND, OR, *, ?, vieme vyhľadávať presné výrazy s využitím “”. Všetky tieto príkazy je možné zadávať do konzoly. Bol implemenetovaný prepínač -n, za ktorým ide číslená hodnota, ktorá udáva maximálny počet zobrazených výsledkov, defaultne je počet výsledkov nastavený na 50.