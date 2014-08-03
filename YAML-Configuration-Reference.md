TailStreamer is configured with a `tailstreamer.yml` file.

    auth:
        users:
            - username: <username> 
              password: <hashed password>
    server:
        port: <port>
    ssl:
        enable: true
        port: <SSL port>
        keystore: <path to keystore>
        keystorePassword: <password>
        keystoreType: <keystore type, e.g. JKS>
        keyAlias: <SSL key alias>