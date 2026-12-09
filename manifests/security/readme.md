openssl genrsa -out adam.key 3072
openssl req -new -key adam.key -out adam.csr -subj "/CN=adam"