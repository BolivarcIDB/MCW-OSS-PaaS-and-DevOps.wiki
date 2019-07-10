mongodb://best-for-you-db-ac:eLZf6mJZitsMovvB848v5c609Ojz8qAWzzAvUaH2Wdnpv3ecQM5tGBmGVtBPFjHA8IGZDO3IczcwByaVqdRUGQ==@best-for-you-db-ac.documents.azure.com:10255/?ssl=true&replicaSet=globaldb

mongodb://best-for-you-db-ac:eLZf6mJZitsMovvB848v5c609Ojz8qAWzzAvUaH2Wdnpv3ecQM5tGBmGVtBPFjHA8IGZDO3IczcwByaVqdRUGQ==@best-for-you-db-ac.documents.azure.com:10255/?ssl=true&replicaSet=globaldb

mongoimport --host best-for-you-db-ac.documents.azure.com:10255 -u best-for-you-db-ac -p eLZf6mJZitsMovvB848v5c609Ojz8qAWzzAvUaH2Wdnpv3ecQM5tGBmGVtBPFjHA8IGZDO3IczcwByaVqdRUGQ== --db best-for-you-organics --collection plans --ssl --sslAllowInvalidCertificates --type json --file plans.json

mongoimport --host best-for-you-db.documents.azure.com:10255 -u best-for-you-db -p miZiDmNrn8TnSAufBvTQsghbYPiQOY69hIHgFhSn7Gf10cvbRLXvqxaherSKY6vQTDrvHHqYyICP4OcLncqWew== --db best-for-you-organics --collection users --ssl --sslAllowInvalidCertificates --type json --file users.json

bestforyouresgistryac.azurecr.io

docker build --rm -f "Dockerfile" -t bestforyouresgistryac.azurecr.io/best-for-you-organics:latest .

bestforyouresgistryac.azurecr.io

bestforyouresgistryac

5BVMc13cMm+/Pe6wW4OA0iDqn1x77Bf7

kNRoiHHqPLuLPQV1Crq=mwtQ4SiAPfvs


docker login bestforyouresgistryac.azurecr.io -u bestforyouresgistryac
