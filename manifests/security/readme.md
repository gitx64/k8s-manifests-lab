openssl genrsa -out krishna.key 3072
openssl req -new -key krishna.key -out krishna.csr -subj "/CN=krishna"
