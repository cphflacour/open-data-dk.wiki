ej

 

Jeg har lagt SSL på vores ckan-site, www.odaa.dk

 

Her lidt erfaringer fra denne process.

 

I første omgang ønskede jeg at få http og https-udgaverne til at køre side-om-side for at være sikker på at https virkede.

Dels for at luge ud i link til http (f.eks. billederne) og dels for at sikre at man ikke - pga et link - blev sendt tilbage til http.

 

Jeg har så lavet viderestilling ved login, dvs når man ønsker at logge ind/registere sig sendes man over til https. Ved logout sendes man pt. ikke tilbage til http.

 

Jeg ønsker ikke at skifte fuldstændigt til https ved at lave redirect ved alle forespørsler til http.

Det skyldes at jeg ikke er sikker på om alle de eksterne scripts m.m. der henter/sender data faktisk kan håndtere en redirect ved f.eks. en POST.

 

En måde at løse det på kunne være at lave viderestilling ved alle request bortset fra api-kaldene.

 

Serverens setup:

Serveren består af nginx, apache og ckan/python.

Nginx' opsætning indeholder et server-directiv (der håndterer www.odaa.dk) som proxi'er request til apache på port 8080 (via proxy_pass).

Apache starter så ckan/python-scriptet apache.wsgi via en WSGIScriptAlias. Konfigurationen til apache.wsgi ligger i filen production.ini

For at få SSL til at virke er der ændringer i nginx-opsætningen og i production.ini.

Server-directivet for ssl er en kopi af www.odaa.dk hvor der er tilføjet de relevante ssl-direktiver med sti til certifikatet m.m. Jeg har ikke tilføjet ”Strict-Transport-Security” (endnu)

Det er i øvrigt et letsencrypt-certifikat men det er en anden historie. Sitet får ”A” på www.ssllabs.com

Begge server-direktiver fik tilføjet nogle ekstra headers:

proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header X-Forwarded-Server $host;
proxy_set_header X-Forwarded-Host $host;

De to sidste er muligvis irrelevante.

Mit første forsøg gik på at proxie ssl-udgaven til sit eget python-script/production.ini (via en anden port i apache) så jeg kunne sætte parameteren "ckan.site_url" med https.

Det virkede dog ikke - selvom jeg var på https blev jeg sendt til http efter login (og det ville så kun være en halv løsning).

Men denne linje under nginx server-directiv løste dette:

proxy_redirect http:// https://;

Den ekstra proxy-port jeg havde etableret blev fjernet så der kun er én production.ini at vedligeholde.

Konsekvensen (som jeg har opdaget) er at udsendte mail (f.eks. i forbindelse med glemt password) indeholder http-link hvor det nok burde være https. Man bliver dog sendt til https-sitet.

Jeg har også tilføjet "who.secure = True" til production.ini som sørger for at cookien er secure.

Det ser ud til at nogle dele i ckan faktisk fanger at det er https via X-Forwarded-Proto - det tror jeg previeweren f.eks. gør.

Andre dele fejler selvom det endda står i ckan.site_url at det er https - som jeg oplevede ved login.
En nyere udgave af ckan har muligvis taget hånd om det.

Som nævnt ovenfor kunne man overveje at sende alle request bortset fra api-kaldene til https men om jeg gør det eller ikke ved jeg dog ikke.

 
mvh

Steen

PS - jeg sender denne tekst rundt - senere kan jeg evt. lægge opdateringer i opendatas issuetracker på github eller i det vi nu finder kan bruges som arbejdsredskab.