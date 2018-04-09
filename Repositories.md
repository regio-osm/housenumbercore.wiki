# housenumberclient
The evaluation of a municipality happens in this repo.
One instance runs directly on server and will be executed every view minutes.
First, it checks, if another regular instance is already running. In this case, it stopps.
If it is the only one regular instance, it asks housenumberserverAPI for open regular planed evaluations.
For every open evaluation, it get the official housenumber list, get actual housenumbers in OSM from overpass and process the evaluation. At last, it sends the evaluation result to housenumberserverAPI for storing in housenumber DB.

A seconds instance will be executed every view minutes as "housenumberinstantclient".
This instance ask housenubmerserverAPI for open instant evaluations, which were requested from end users via frontend website.
It works in same steps like the regular instance.

This client project could be used standalone, if a use has a own housnumber list, which he or she can't make public.

The client could also be run on a client personal computer or on a website to process evaluations and get in contact with regio-osm.de via housenumberserverAPI. But up to now, the so processed evaluations will not be stored on regio-osm.de, because there is still no authentication process to trust such processed client evaluations.

# housenumerserverAPI
The server API runs on regio-osm.de Server as a tomcat servlet application.
It has some API functions to inform, which evaluations are planed to process, which are general available, delivers a official housenumber list and get the result of a client processed evaluation to store it in the housenumber DB.

# housenumbercore
In this repo, somme programs are available to import new or update existing housenumber lists. Up to now (2018-04), the programs will be started manually direclty on server in terminal sessions.
It is planned for near future, to allow update of existing housenumber lists automatically on a timely planned rhythm.

All projects above are available on github.com as public repositories and they are projects, written in java as java programs or servlet (only housenumberserverAPI).

# regio-osm (in a private repo on gitlab.com)
In this project, the complete web frontend on regio-osm.de, both for housenumber evaluations and for listofstreets evaluations, is stored.

It is written in node.js and it must run directly on server, because it reads from and writes to housenumber DB.

This repository is still only available in a private repo on gitlab.com. Please ask regio-osm.de maintainer to get access.

# housenumberfrontend
This projects is still under construction. It will be the future web frontend for housenumber evaluations and it is the open source variation of the existing frontend in private repo regio-osm.

The urls on this frontend ware translated to english language and the DB-connections are proved to be more up to date.
