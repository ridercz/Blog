<!-- dcterms:title = NemesIIS - ihned opravujte závažnou zranitelnost v IIS a .NET Frameworku! -->
<!-- dcterms:abstract = Byla objevena velice závažná RCE zranitelnost v .NET Frameworku a IIS, která umožňuje široké útoky na velké množství web serverů na Windows. K dispozici je oprava, kterou je třeba neprodleně nainstalovat. Tento problém je mnohem závažnější, než nedávné objevy AI v kryptografii. -->
<!-- dcterms:creator = Michal Altair Valášek -->
<!-- x4w:pictureUrl = /perex-pictures/2026/20261209-nemesiis.jpg -->
<!-- x4w:pictureWidth = 150 -->
<!-- x4w:pictureHeight = 150 -->
<!-- x4w:coverUrl = /cover-pictures/2026/20261209-nemesiis.jpg -->
<!-- x4w:coverCredits = Searchlight Labs, slcyber.io -->
<!-- x4w:category = Security -->
<!-- x4w:category = IT -->
<!-- dcterms:date = 2026-12-09 -->

Všechny verze Microsoft .NET Frameworku obsahují závažnou bezpečnostní chybu, která umožňuje komukoliv pomocí neautentizovaného HTTP/HTTPS requestu na Microsoft IIS spustit vlastní kód (RCE, remote code execution). To může vést k dalekosáhlým následkům, včetně totální kompromitace serveru. K dispozici je oprava, **neprodleně** proto aktualizujte všechny své Windows servery, na kterých je web server IIS. **Je nutné reagovat ihned, protože chyba je již nyní zneužívána in the wild.**

Problém se netýká aktuální verze .NETu (".NET Core"), ale starší generace, .NET Frameworku. Ten je ale na Windows Serveru instalován by default a jeho podpora je na IIS zpravidla zapnuta. Ohroženy tedy mohou být i servery, na kterých vědomě není stará verze ASP.NET provozována, případně servery na nichž jsou instalovány aplikace, které IIS používají - namátkou třeba Microsoft Exchange nebo reporting Microsoft SQL Serveru a celá řada dalších.

Tato zranitelnost je označnována jako "NemesIIS" a bylo jí přiděleno ID [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748).

Problém se netýká běžných koncových uživatelů. Týká se správců serverů, kteří provozují web servery.

Tento problém je z praktického hlediska mnohem vážnější, než nedávno odhalené pokroky AI v oblasti kryptografie. Není to tak sexy, ale je to iminentní nebezpečí!

## O co jde

[Adam Kues ze společnosti Searchlight Labs](https://www.slcyber.io/research/nemesiis) objevil za pomoci OpenAI a umělé inteligence tuto zranitelnost. Ta spočívá v tom, že na server je učiněn specifický HTTP požadavek. Chyba v .NET Frameworku způsobí, že jeho část je přímo vykonána na daném serveru. Jediné co je třeba je, aby útočník dokázal na daný server udělat HTTP request a aby na serveru byla nainstalována podpora pro ASP.NET v .NET Frameworku, což je typický stav.

Tomuto druhu chyby se říká RCE - Remote Code Execution, vzdálené vykonání kódu. Jeho následkem může být naprosto cokoliv, co může udělat uživatel, pod jehož identitou daný kód běží. Nejjednodušší je Denial of Service útok tím, že se spustí nevalidní kód a příslušná služba prostě "spadne". Nicméně lze tak získat přístup k citlivým datům, modifikovat data či aplikaci a celou řadu nepříjemných věcí.

## Jak postupovat

**Nejjednodušší řešení je prostě spustit Windows Update.** Oprava je již k dispozici a je podle všech dostupných informací bezproblémová. Je nicméně nutné po její instalaci systém restartovat.

Nemůžete-li použít automatické aktualizace, v [security bulletinu](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748) na webu Microsoftu je odkaz na konkrétní aktualizační balíčky pro postižené frameworky a operační systémy.

Vzhledem k tomu, že zneužití vyžaduje zaslání velmi netypického HTTP/HTTPS requestu, může aplikaci ochránit předřazený aplikační firewall (WAF - Web Application Firewall), jsou-li na něm nastavena dostatečně restriktivní pravidla. Nepomůže ale standardní firewall, který pracuje jenom na nižších úrovních a filtruje pomocí běžných pravidel na základě použitých portů.

V omezené míře mohou pomoci služby typu CloudFlare, protože u nich se dá očekávat, že tyto pokusy zachytí. Nicméně pokud je na zdrojové servery umožněn přímý přístup z Internetu (tj. nejsou na síťové úrovni blokovány přístupy z jiných sítí než jsou proxies daného poskytovatele), jsou nadále zranitelné, pokud útočník dokáže zjistit, které to jsou.

Ohroženy jsou i intranetové servery, které nejsou dostupné z Internetu vůbec. Útok může přijít i z vnitřní sítě a je jenom otázkou krátkého času, než se dostane do běžného arzenálu autorů malware.

> Pokud nemáte nikoho, kdo by byl schopen na vašem systému opravu rychle provést, [kontaktujte mne](https://www.rider.cz/#contact), v mezích svých možností vám rád pomohu.

## Proč je tato chyba tak nebezpečná

Této zranitelnosti bylo přiřazeno CVSS skóre 9.8 z 10 možných. Je snadno zneužitelná, postižené servery jsou z logiky věci typicky dostupné přímo z Internetu, může mít dalekosáhlé následky a útok se dá automatizovat.

~~V době vydání tohoto článku nebyly zaznamenány masivní útoky in the wild a není veřejně dostupný žádný nástroj, který by umožňoval NemesIIS využít. Vzhledem k nástupu AI lze nicméně očekávat, že tento stav se změní spíše v řádu hodin, než v řádu dnů nebo týdnů, jak bylo dříve zvykem. Je nepochybné, že v této chvíli existuje řada týmů po celém světě, které reverzním inženýrstvím ze zveřejněné opravy zjišťují, jak přesně tento problém vznikl a jak ho využít.~~

**Již nyní jsou [podle Martina Zugece ze společnosti BitDefender](https://www.bitdefender.com/en-us/blog/businessinsights/technical-advisory-nemesiis-rce-in-iis-and-aspnet-framework-cve-2026-142748?cid=soc%7Cn%7Csprout%7Cemp&blaid=9196451) zaznamenány útoky in the wild po celém světě a existuje veřejně dostupný proof of concept kód.**

Je tedy nezbytné příslušné opravy instalovat bezodkladně.