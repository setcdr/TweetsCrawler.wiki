#### TWITTER TAG FILTERING RESULTS FOR CRAWLING
`https://twitter.com/search?q=%23us%20%23elections&src=typd`

#### ADD FIRST URLS TO /URLS/SEED FILE THEN INJECT 
`./bin/nutch inject crawl/crawldb urls`

#### GENERATE
`./bin/nutch inject crawl/crawldb urls`

#### ROUND TRIP CRAWLING DEEP LEVEL N
`./bin/crawl -s urls/ crawlingDir N`

#### INVERTILINKS COMMAND FOR NUTCH AFTER FETCHING AND PARSING
`bin/nutch invertlinks crawl/linkdb -dir crawl/segments`

#### PUSH DATA INTO SOLR FROM NUTCH
`./bin/nutch solrindex http://127.0.0.1:8983/solr/nutch/ crawl/crawldb -linkdb crawl/linkdb crawl/segments/`

#### BETTER USE THIS
`bin/nutch index crawl/crawldb/ -linkdb crawl/linkdb/ crawl/segments/* -filter -normalize -deleteGone`

#### CREATE NEW CORE INSIDE SOLR
`/bin/solr create -c nutch -d /server/solr/configsets/nutch/conf/`


#### LIST
`https://twitter.com/GOP`<br>
`https://twitter.com/SenateGOP`<br>
`https://twitter.com/realDonaldTrump`<br>
`https://twitter.com/StateDept`<br>
`https://twitter.com/SenateDems`<br>
`https://twitter.com/HouseDemocrats`<br>



`+^https?://twitter\.com/`<br>
`+^https?://twitter\.com/GOP`<br>
`+^https?://twitter\.com/SenateGOP`<br>
`+^https?://twitter\.com/realDonaldTrump`<br>
`+^https?://twitter\.com/StateDept`<br>
`+^https?://twitter\.com/SenateDems`<br>
`+^https?://twitter\.com/HouseDemocrats`<br>

`-^https?://twitter\.com/([a-zA-Z0-9-#?=])*/followers`<br>
`-^https?://twitter\.com/([a-zA-Z0-9-#?=])*/following`<br>
`-^https?://twitter\.com/([a-zA-Z0-9-#?=])*/likes`<br>
`-^https?://twitter\.com/([a-zA-Z0-9-#?=])*/lists`<br>
`-^https?://twitter\.com/([a-zA-Z0-9-#?=])*/moments`<br>
`-^https?://twitter\.com/([a-zA-Z0-9-#?=])*/media`<br>

--------------

`+^https?://([a-z0-9-]+\.)*twitter\.com/`<br>
`-^https?://([a-z0-9-]+\.)*twitter\.com/([a-z0-9-])/followers`<br>

`-^https?://twitter\.com/([a-zA-Z0-9-]+/)*followers`<br>
`-^https?://twitter\.com/([a-zA-Z0-9-]+/)*following`<br>
`-^https?://twitter\.com/([a-zA-Z0-9-]+/)*moments`<br>
`-^https?://twitter\.com/([a-zA-Z0-9-]+/)*lists`<br>
`-^https?://twitter\.com/([a-zA-Z0-9-]+/)*likes`<br>
`-^https?://twitter\.com/([a-zA-Z0-9-]+/)*status`<br>
`-^https?://twitter\.com/([a-zA-Z0-9-]+/)*with_replies`<br>
`-^https?://twitter\.com/([a-zA-Z0-9-]+/)*media`<br>

`-^https?://twitter\.com/SenateDems/([a-z0-9-])`<br>
`-^https?://twitter\.com/SenateGOP/([a-z0-9-])`<br>
`-^https?://twitter\.com/HouseDemocrats/([a-z0-9-])`<br>
`-^https?://twitter\.com/StateDept/([a-z0-9-])`<br>
`-^https?://twitter\.com/POTUS/([a-z0-9-])`<br>

`+^https?://twitter\.com/GOP`<br>
`+^https?://twitter\.com/SenateGOP`<br>
`+^https?://twitter\.com/realDonaldTrump`<br>
`+^https?://twitter\.com/StateDept`<br>
`+^https?://twitter\.com/SenateDems`<br>
`+^https?://twitter\.com/HouseDemocrats`<br>
`+^https?://twitter\.com/POTUS`<br>

---------------


`+^https?://twitter\.com/GOP`<br>
`+^https?://twitter\.com/SenateGOP`<br>
`+^https?://twitter\.com/realDonaldTrump`<br>
`+^https?://twitter\.com/StateDept`<br>
`+^https?://twitter\.com/SenateDems`<br>
`+^https?://twitter\.com/HouseDemocrats`<br>
`+^https?://twitter\.com/POTUS`<br>
`+^https?://twitter\.com/InsideElections`<br>
`+^https?://twitter\.com/NVElect`<br>
`+^https?://twitter\.com/illinoissbe`<br>
`+^https?://twitter\.com/ElectionsAB`<br>
`+^https?://twitter\.com/oregonelections`<br>
`+^https?://twitter\.com/WI_Elections`<br>
`+^https?://twitter\.com/DenverElections`<br>
`+^https?://twitter\.com/md_sbe`<br>
`+^https?://twitter\.com/ElectionsUtah`<br>
`+^https?://twitter\.com/PredictIt`<br>

----------------------

`https://twitter.com/GOP`<br>
`https://twitter.com/SenateGOP`<br>
`https://twitter.com/realDonaldTrump`<br>
`https://twitter.com/StateDept`<br>
`https://twitter.com/SenateDems`<br>
`https://twitter.com/POTUS`<br>
`https://twitter.com/InsideElections`<br>
`https://twitter.com/NVElect`<br>
`https://twitter.com/illinoissbe`<br>
`https://twitter.com/ElectionsAB`<br>
`https://twitter.com/oregonelections`<br>
`https://twitter.com/WI_Elections`<br>
`https://twitter.com/DenverElections`<br>
`https://twitter.com/md_sbe`<br>
`https://twitter.com/ElectionsUtah`<br>
`https://twitter.com/PredictIt`<br>