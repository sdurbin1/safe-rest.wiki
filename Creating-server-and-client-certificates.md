Create CA Certificate

    openssl req -out ca.pem -new -x509

Create server key and certificate

    openssl genrsa -out server.key 4096
    openssl req -key server.key -new -out server.req
    echo 1000 > ca.srl
    openssl x509 -req -in server.req -CA ca.pem -CAkey privkey.pem -out server.pem

Create client key and certificate 

    openssl genrsa -out client.key 4096
    openssl req -key client.key -new -out client.req

Generate client .p12 

    openssl pkcs12 -export -out client.p12 -inkey client.key -in client.pem -certfile ca.pem