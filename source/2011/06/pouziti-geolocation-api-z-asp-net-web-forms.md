<!-- dcterms:identifier = aspnetcz#327 -->
<!-- dcterms:title = Použití Geolocation API z ASP.NET Web Forms -->
<!-- dcterms:abstract = Jedna z novinek, které nabízejí současné prohlížeče, je Geolocation API. Prohlížeč umí zjistit, kde se fyzicky nacházíte a tuto informaci (po vašem předchozím souhlasu) stránce pomocí JavaScriptu sdělit. Podíváme se, jak tuto funkci můžete využít a nabídnu vám hotovou komponentu pro ASP.NET Web Forms, která to zajišťuje. -->
<!-- np9:categoryId = 1 -->
<!-- x4w:category = IT -->
<!-- np9:authorId = 1 -->
<!-- np9:authorEmail = michal.valasek@altairis.cz -->
<!-- dcterms:creator = Michal Altair Valášek -->
<!-- dcterms:created = 2011-06-29T23:06:34.787+02:00 -->
<!-- dcterms:dateSubmitted = 2011-06-29T23:10:24.803+02:00 -->
<!-- dcterms:date = 2011-06-29T00:00:00+02:00 -->
<!-- x4w:pictureWidth = 150 -->
<!-- x4w:pictureHeight = 150 -->
<!-- x4w:pictureUrl = /perex-pictures/2010/20100603-geograficka-data-v-net-1-spatial-funkce-sql-serveru-2008.png -->

<p>Jedna z novinek, které nabízejí současné prohlížeče (od verzí: IE 9, FF 3.5, Chrome 5.0, Safari 5.0, Opera 10.60) je Geolocation API. Prohlížeč umí zjistit, kde se fyzicky nacházíte a tuto informaci (po vašem předchozím souhlasu) stránce pomocí JavaScriptu sdělit. Podíváme se, jak tuto funkci můžete využít a nabídnu vám hotovou komponentu pro ASP.NET Web Forms, která to zajišťuje.</p>
<h2>Co je Geolocation API a jak funguje?</h2>
<p>Geolocation API je technologie (definovaná <a href="http://www.w3.org/TR/geolocation-API/">specifikací W3C</a>), která umožňuje v kompatibilních prohlížečích z JavaScriptu zjistit, kde se právě fyzicky nachází zařízení, které stránku prohlíží. Webové aplikace mohou tuto informaci využít celou řadou způsobů, typicky například "najdi nejbližší pobočku" atd. Ještě větší využití nabízí geolokace v mobilních zařízeních.</p>
<p>Standard definuje jenom rozhraní (API), kterým si aplikace může vyžádat informaci o poloze. Nijak neřeší, jakým způsobem má zařízení tyto informace získat. Nabízí se samozřejmě použití GPS, ale to není vždy možné nebo účelné. GPS přijímač je většinou jenom v mobilních telefonech, běžné počítače a notebooky jím obvykle nedisponují. Také nefunguje uvnitř budov a jeho použití může být energeticky dost náročné.</p>
<p>Skutečnou implementaci v mobilních zařízeních jsem nezkoumal, ale v případě desktopových zařízení lokalizace probíhá na základě IP adresy a dostupných WiFi sítí. V případě požadavku na lokalizaci browser sesbírá údaje o okolních WiFi sítích, tedy jejich názvy, MAC adresy AP a sílu signálu. Tyto údaje pošle lokalizační službě, která je porovná se svou databází WiFi AP se známým umístěním a na základě toho vypočítá pravděpodobnou polohu, kterou pošle zpět. Při výpočtu používá také IP adresu, z níž požadavek přišel. Pokud zařízení nemá WiFi a nebo je vypnutá, jedná se o jediný zdroj, z něhož může být poloha odvozena.</p>
<h3>Microsoft Internet Explorer</h3>
<p>MSIE 9.0 pošle na adresu <a href="https://inference.location.live.net/inferenceservice/v21/Pox/GetLocationUsingFingerprint">https://inference.location.live.net/inferenceservice/v21/Pox/GetLocationUsingFingerprint</a> následující požadavek (formátováno, zkráceno a mírně cenzurováno):</p>
<pre style="background: white; color: black; font-family: consolas;"><span style="color: blue;">&lt;</span><span style="color: rgb(163, 21, 21);">GetLocationUsingFingerprint</span><span style="color: blue;">&nbsp;</span><span style="color: red;">xmlns</span><span style="color: blue;">=</span>"<span style="color: blue;">http://inference.location.live.com</span>"<span style="color: blue;">&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">RequestHeader</span><span style="color: blue;">&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">Timestamp</span><span style="color: blue;">&gt;</span>2011-06-29T19:32:17.0000094Z<span style="color: blue;">&lt;/</span><span style="color: rgb(163, 21, 21);">Timestamp</span><span style="color: blue;">&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">ApplicationId</span><span style="color: blue;">&gt;</span>e1e71f6b-2149-45f3-a298-a20682ab5017<span style="color: blue;">&lt;/</span><span style="color: rgb(163, 21, 21);">ApplicationId</span><span style="color: blue;">&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">TrackingId</span><span style="color: blue;">&gt;</span>00000000-0000-0000-0000-000000000000<span style="color: blue;">&lt;/</span><span style="color: rgb(163, 21, 21);">TrackingId</span><span style="color: blue;">&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">DeviceProfile</span><span style="color: blue;">&nbsp;</span><span style="color: red;">ClientGuid</span><span style="color: blue;">=</span>"<span style="color: blue;">00000000-0000-0000-0000-000000000000</span>"
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="color: red;">Platform</span><span style="color: blue;">=</span>"<span style="color: blue;">Windows7</span>"<span style="color: blue;">&nbsp;</span><span style="color: red;">ExtendedDeviceInfo</span><span style="color: blue;">=</span>""
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="color: red;">DeviceType</span><span style="color: blue;">=</span>"<span style="color: blue;">PC</span>"<span style="color: blue;">&nbsp;</span><span style="color: red;">LFVersion</span><span style="color: blue;">=</span>"<span style="color: blue;">9.0.8112.16430</span>"
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="color: red;">OSVersion</span><span style="color: blue;">=</span>"<span style="color: blue;">7601.17592.amd64fre.win7sp1_gdr.110408-1631</span>"<span style="color: blue;">&nbsp;/&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">Authorization</span><span style="color: blue;">&nbsp;/&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&lt;/</span><span style="color: rgb(163, 21, 21);">RequestHeader</span><span style="color: blue;">&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">BeaconFingerprint</span><span style="color: blue;">&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">Detections</span><span style="color: blue;">&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">Wifi7</span><span style="color: blue;">&nbsp;</span><span style="color: red;">BssId</span><span style="color: blue;">=</span>"<span style="color: blue;">1c:af:f7:xx:xx:xx</span>"<span style="color: blue;">&nbsp;</span><span style="color: red;">rssi</span><span style="color: blue;">=</span>"<span style="color: blue;">-29</span>"<span style="color: blue;">&nbsp;/&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">Wifi7</span><span style="color: blue;">&nbsp;</span><span style="color: red;">BssId</span><span style="color: blue;">=</span>"<span style="color: blue;">1c:bd:b9:xx:xx:xx</span>"<span style="color: blue;">&nbsp;</span><span style="color: red;">rssi</span><span style="color: blue;">=</span>"<span style="color: blue;">-34</span>"<span style="color: blue;">&nbsp;/&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/</span><span style="color: rgb(163, 21, 21);">Detections</span><span style="color: blue;">&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&lt;/</span><span style="color: rgb(163, 21, 21);">BeaconFingerprint</span><span style="color: blue;">&gt;</span>
<span style="color: blue;">&lt;/</span><span style="color: rgb(163, 21, 21);">GetLocationUsingFingerprint</span><span style="color: blue;">&gt;</span></pre>
<p>Jako odpověď dostane zpět XML dokument s informacemi o poloze:</p>
<pre style="background: white; color: black; font-family: consolas;"><span style="color: blue;">&lt;</span><span style="color: rgb(163, 21, 21);">GetLocationUsingFingerprintResponse</span><span style="color: blue;">&nbsp;</span><span style="color: red;">xmlns</span><span style="color: blue;">=</span>"<span style="color: blue;">http://inference.location.live.com</span>"<span style="color: blue;">&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">GetLocationUsingFingerprintResult</span><span style="color: blue;">&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">ResponseStatus</span><span style="color: blue;">&gt;</span>Success<span style="color: blue;">&lt;/</span><span style="color: rgb(163, 21, 21);">ResponseStatus</span><span style="color: blue;">&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">LocationResult</span><span style="color: blue;">&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">ResolverStatus</span><span style="color: blue;">&nbsp;</span><span style="color: red;">Status</span><span style="color: blue;">=</span>"<span style="color: blue;">Success</span>"<span style="color: blue;">&nbsp;</span><span style="color: red;">Source</span><span style="color: blue;">=</span>"<span style="color: blue;">Internal</span>"<span style="color: blue;">/&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">ResolvedPosition</span><span style="color: blue;">&nbsp;</span><span style="color: red;">Latitude</span><span style="color: blue;">=</span>"<span style="color: blue;">52.16274</span>"<span style="color: blue;">&nbsp;</span><span style="color: red;">Longitude</span><span style="color: blue;">=</span>"<span style="color: blue;">21.04295</span>"<span style="color: blue;">&nbsp;</span><span style="color: red;">Altitude</span><span style="color: blue;">=</span>"<span style="color: blue;">0</span>"<span style="color: blue;">/&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">RadialUncertainty</span><span style="color: blue;">&gt;</span>500<span style="color: blue;">&lt;/</span><span style="color: rgb(163, 21, 21);">RadialUncertainty</span><span style="color: blue;">&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">TileResult</span><span style="color: blue;">/&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">TrackingId</span><span style="color: blue;">&gt;</span>00000000-0000-0000-0000-000000000000<span style="color: blue;">&lt;/</span><span style="color: rgb(163, 21, 21);">TrackingId</span><span style="color: blue;">&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/</span><span style="color: rgb(163, 21, 21);">LocationResult</span><span style="color: blue;">&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;</span><span style="color: rgb(163, 21, 21);">ExtendedV21Result</span><span style="color: blue;">&nbsp;</span><span style="color: red;">CrowdSourcingLevel</span><span style="color: blue;">=</span>"<span style="color: blue;">Medium</span>"
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span style="color: red;">ServerUtcTime</span><span style="color: blue;">=</span>"<span style="color: blue;">2011-06-29T19:32:18.3846551Z</span>"<span style="color: blue;">/&gt;</span>
<span style="color: blue;">&nbsp;&nbsp;&nbsp;&nbsp;&lt;/</span><span style="color: rgb(163, 21, 21);">GetLocationUsingFingerprintResult</span><span style="color: blue;">&gt;</span>
<span style="color: blue;">&lt;/</span><span style="color: rgb(163, 21, 21);">GetLocationUsingFingerprintResponse</span><span style="color: blue;">&gt;</span></pre>
<p>Lokalizační služba Microsoftu v mém případě moc nefunguje a vytrvale mne umisťuje kamsi do centra Varšavy. Zde se projevuje jedna ze zásadních nevýhod crowdsourcingového určování polohy: předpokládá, že MAC adresy WiFi AP budou unikátní (zkušenost praví, že MAC adresy čehokoliv nejsou zase až tak unikátní, jak by měly být) a že budou neměnné. Některé z AP v mém okolí má zjevně dvojče v Polsku.</p>
<h3>Google</h3>
<p>Ostatní prohlížeče používají geolokační službu od Google. Například Chrome se táže adresy <a href="https://www.google.com/loc/json" title="https://www.google.com/loc/json">https://www.google.com/loc/json</a> a posílá jí v JSON serializaci následující data (též zkráceno, formátováno a mírně cenzurováno):</p>
<pre style="background: white; color: black; font-family: consolas;">{
&nbsp;&nbsp;<span style="color: maroon;">"access_token"</span>:&nbsp;<span style="color: maroon;">"x:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"</span>,
&nbsp;&nbsp;<span style="color: maroon;">"host"</span>:&nbsp;<span style="color: maroon;">"localhost"</span>,
&nbsp;&nbsp;<span style="color: maroon;">"radio_type"</span>:&nbsp;<span style="color: maroon;">"unknown"</span>,
&nbsp;&nbsp;<span style="color: maroon;">"request_address"</span>:&nbsp;<span style="color: blue;">false</span>,
&nbsp;&nbsp;<span style="color: maroon;">"version"</span>:&nbsp;<span style="color: maroon;">"1.1.0"</span>,
&nbsp;&nbsp;<span style="color: maroon;">"wifi_towers"</span>:&nbsp;[
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: maroon;">"age"</span>:&nbsp;0,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: maroon;">"mac_address"</span>:&nbsp;<span style="color: maroon;">"00-0e-2e-xx-xx-xx"</span>,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: maroon;">"signal_strength"</span>:&nbsp;-59,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: maroon;">"ssid"</span>:&nbsp;<span style="color: maroon;">"corp.altairis.cz"</span>
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: maroon;">"age"</span>:&nbsp;0,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: maroon;">"mac_address"</span>:&nbsp;<span style="color: maroon;">"1c-af-f7-xx-xx-xx"</span>,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: maroon;">"signal_strength"</span>:&nbsp;-29,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: maroon;">"ssid"</span>:&nbsp;<span style="color: maroon;">"brno.public.altairis.cz"</span>
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: maroon;">"age"</span>:&nbsp;0,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: maroon;">"mac_address"</span>:&nbsp;<span style="color: maroon;">"1c-bd-b9-xx-xx-xx"</span>,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: maroon;">"signal_strength"</span>:&nbsp;-38,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: maroon;">"ssid"</span>:&nbsp;<span style="color: maroon;">"corp.altairis.cz"</span>
&nbsp;&nbsp;&nbsp;&nbsp;},
&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;]
}</pre>
<p>Zpět obdrží opět JSON serializovanou informaci:</p>
<pre style="background: white; color: black; font-family: consolas;">{
&nbsp;&nbsp;<span style="color: maroon;">"location"</span>:&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: maroon;">"latitude"</span>:&nbsp;49.123456,
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: maroon;">"longitude"</span>:&nbsp;16.123456,
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color: maroon;">"accuracy"</span>:&nbsp;144.0
&nbsp;&nbsp;}
}</pre>
<p>Je vidět, že Google má (zřejmě i zásluhou StreetView wardrivingu) lepší databáze, pozici určil s mnohem větší reálnou přesností. Obecně i Microsoftu to docela funguje, jenom u mne doma ne.</p>
<p>Pokud je WiFi vypnutá, přesnost se výrazně sníží. Google mne v takovém případě hodí do centra Brna (předpokládám, že dokáže zjistit, že jsem v Brně a nic víc). Podle Microsoftu jsem pořád ve Varšavě, ale předpokládám, že se to nějak cacheuje, protože v Praze to fungovalo docela dobře.</p>
<h2>Soukromí</h2>
<p>Stránka samozřejmě nemůže získat informace o poloze jenom tak, bez souhlasu uživatele. Pokud se stránka pokusí použít geolokaci, prohlížeč vás na to upozorní a vyžádá si váš souhlas. Všechny prohlížeče tak činí neintruzivním způsobem, ukážou někde nějakou "bublinu", nevyhodí klasický obtěžující dialog. Takhle to vypadá v IE 9:</p>
<p><a href="https://www.cdn.altairis.cz/Blog/2011/20110629-geolocation_2.png"><img width="610" height="137" title="geolocation" style="margin-right: auto; margin-left: auto; float: none; display: block;" alt="geolocation" src="https://www.cdn.altairis.cz/Blog/2011/20110629-geolocation_thumb.png"></a></p>
<p>Z hlediska webového uživatele tedy valné nebezpečí nehrozí. Otázky však vyvolávají samotné WPS (WiFi Positioning Systems), tedy shora popsaná metoda shromažďování dat o pozici WiFi AP. Dobrý úvod do problematiky najdete například na webu <a href="http://www.identityblog.com/?p=1191">Kima Camerona</a>.</p>
<h2>Implementace v JavaScriptu</h2>
<p>Využití Geolocation API v JavaScriptu je poměrně dobře popsáno <a href="http://www.w3.org/TR/geolocation-API/">v samotném standardu</a>, včetně ukázkového kódu. Dokonce i JavaScriptoví začátečníci, jako jsem já, by si s ním měli umět poradit. O vše se stará objekt <em>navigator.geolocation</em> (pokud je <em>null</em>, tak prohlížeč geolokaci nepodporuje). Ten má metodu <em>getCurrentPosition</em>, která volá dva callbacky, jeden pro úspěch a jeden pro případ selhání. </p>
<p>Lze také určit parametry zjištění pozice:</p>
<ul>
    <li><em>enableHighAccuracy</em> říká, že prohlížeč má použít nejpřesnější možnou metodu určení, a to i za cenu delšího zjišťování polohy a nebo vyšší spotřeby energie. Základní myšlenka je taková, že např. mobilní zařízení může běžně používat určení polohy podle GSM sítě nebo WiFi, což je méně náročné, ale aplikace si může vyžádat zapnutí GPS modulu ve chvíli, kdy potřebuje přesnou polohu, například pro navigaci. Není mi známo, nakolik je tato idea v praxi implementována. Výchozí hodnota je <em>false</em>. </li>
    <li><em>maximumAge</em> povoluje prohlížeči použít nacacheovanou hodnotu známou z minula, pokud je novější než daný počet milisekund. Pokud je hodnota nepřítomna nebo nastavena na 0, nesmí prohlážeč cacheovanou hodnotu použít. Podle mých testů v praxi všechny desktopové prohlížeče tuto hodnotu ignorují a cacheují si, jak je jim libo. </li>
    <li><em>timeout</em> říká, do kolika milisekund musí být získána odpověď. Nestihne-li se to, zahlásí volání chybu. Pokud je hodnota nepřítomna nebo nastavena na <em>Infinity</em>, timeout neexistuje. V tomto čase není zahrnuto čekání na odpověď uživatele, zda s geolokací souhlasí. Vaše implementace by tedy měla počítat s tím, že se nedočká vůbec žádného callbacku, pokud bude uživatel výzvu prostě ignorovat. </li>
</ul>
<p>V případě úspěšného získání pozice se zavolá callback, který obdrží informace o poloze a případně též směru a rychlosti pohybu (testované desktopové prohlížeče toto vcelku logicky nepodporují). Také dostanete timestamp, čas k němuž byly údaje zjištěny.</p>
<p>V případě chyby je zavolán jiný callback, který obdrží kód chyby, k němuž došlo (1 = uživatel nesouhlasil, 2 = pozice není dostupná, 3 = timeout).</p>
<p>Kromě toho ještě existuje způsob pro získání pravidelných informací o změnách polohy, ale tím se v tomto článku zabývat nebudeme.</p>
<h2>Implementace v ASP.NET</h2>
<p>Co když potřebujeme získané údaje nějak dostat na serverovou stranu, co ASP.NET? To už Geolocation API neřeší, tomu jde čistě o klientské rozhraní. Záleží samozřejmě na předpokládané aplikaci, někdy bude třeba používat AJAXové callbacky a podobně. Často ale můžete chtít zpracovávat data v rámci odeslaného formuláře stránky samé.</p>
<p>Napsal jsem komponentu, která si na straně klienta zjistí veškeré dostupné údaje pomocí JS Geolocation API a serializuje je do skrytého pole formuláře. Při následném postbacku pak data proparsuje a dává k dispozici pomocí svých vlastností. Zpřístupňuje tedy Geolocation API i těm programátorům, kteří se JavaScriptem nehodlají zabývat.</p>
<p>Komponenta je vyzkoušená v nejnovějších verzích IE, Chrome, Firefoxu a Opery, fungovat by měla i v ostatních prohlížečích (mobilních) a ve starších prohlížečích, které geolokaci nepodporují, se chová mravně.</p>
<p>Stáhněte si <strong><a href="https://www.cdn.altairis.cz/Blog/2011/20110629-Geolocation.zip">zdrojové kódy a ukázkovou aplikaci</a></strong>. Tato komponenta bude součástí další verze <a href="http://altairiswebui.codeplex.com/">Altairis Web UI Toolkitu</a>, ale v současné verzi 2.1.7 dosud není.</p>