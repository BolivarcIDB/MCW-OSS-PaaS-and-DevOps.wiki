mongodb://best-for-you-db-ac:eLZf6mJZitsMovvB848v5c609Ojz8qAWzzAvUaH2Wdnpv3ecQM5tGBmGVtBPFjHA8IGZDO3IczcwByaVqdRUGQ==@best-for-you-db-ac.documents.azure.com:10255/?ssl=true&replicaSet=globaldb

mongoimport --host <your_hostname>:10255 -u <your_username> -p <your_password> --db <your_database> --collection <your_collection> --ssl --sslAllowInvalidCertificates --type json --file <your_collection>.json

