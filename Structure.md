## Route handler
 - public\index
    - app\routeController
    - letId\support\http
    - letId\http\request

## App handler
- app\verso
    - app\validation
    - app\authorization
    - app\mail
    - app\form
- app\configuration
- app\database
- app\environment

## Validation handler
- app\validation (require in both)
    - letId\support\validation
    - letId\assist\validation -> avail

## Authorization handler (require in both)
- app\authorization
    - letId\support\authorization -> avail
    - letId\asset\avail

## Mail handler (require in both)
- app\mail
    - letId\support\mail
    - letId\assist\mail -> avail

## Form handler (app)
- app\form
    - letId\support\form
    - letId\form\request

## Service provider (app)
- service\avail::*
    - letId\support\avail
- service\avail::verso();
- service\avail::verse();


## using...
- validation (util)
    - new app\validation();
    - app\validation::request();
    - letId\service\avail::validation();
- authorization
    - new app\authorization()
    - letId\service\avail::authorization()->...
- mail (util)
    - new app\mail();
    - app\mail::request();
    - letId\service\avail::mail()->...
- form
    - app\form::name()->setting()->response()
    - letId\service\form::name()->setting()->response()
- verso (nav)
    - app\verso::nav()->request();
    - letId\service\verse::nav()->request();
- verse (nav)
    - app\verse::nav()->request();
    - letId\service\verse::nav()->request();
- visits (db)
    - app\visit::hits()->counter();
    - letId\service\visit::requestTable('visits')->requestVisits();




service\database::*

service\avail::*
service\state::*
service\form::*
service\database::*

service\state::visits('visits');
service\state::verso();
service\state::verse();
service\avail::assist()->error_get_last();



routeController
route



## Changed
Letid{namespace/fwName} -> letId
Route -> HttpRoute
Id{namespace/fdName} -> asset

public\index.php -> App\Route -> letId\support\http -> letId\asset\addRequest -> letId\asset\Core


navigateId navigateVerso, navigateVerse
navigationId navigationVerso, navigationVerse
navigatorId navigatorVerso, navigatorVerse
tabId tabVerso, tabVerse
menuId menuVerso, menuVerse
routeId routeVerso, routeVerse
listId listVerso, listVerse
controlId controlVerso, controlVerse
navId navVerso, navVerse
saltId saltVerso, saltVerse


require.consigns
require.register
require.supports
essential elementary archive achieve
app, load, score, scope, avail,
cluster clutch reserve
consign register verso verse

consign assign verso verse
ascore acronym averso averse
assigns acronyms averso averse

acronym allots averso averse
reconsign reassign reverso reverse

initial module verso verse
\letId\cluster\mail
\letId\acronym\mail
\letId\score\mail
\letId\salt\mail
\letId\assign\mail
\letId\controller\mail
\letId\handler\mail
\letId\host\mail
\letId\interid\mail
\letId\interid\mail
\letId\midware\mail
\letId\baseid\mail
\letId\support\mail
Initial Module Verso Verse
ainitial amodule averso averse
scoreInitial scoreModule scoreVersos scoreVerses
loadInitial loadModule loadVersos loadVerses
availInitial availModule availVersos availVerses
coreInitial coreModule coreVersos coreVerses

task, tell, ,sign, done, link, join, bind, glue, load, stop
ask, add, set, has, get, got, fix
