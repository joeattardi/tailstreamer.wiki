TailStreamer has support for SSL. SSL is recommended so that your log data isn't being sent in cleartext over the network. SSL is easy to set up.

# Generate a Certificate
This section describes creating a self-signed certificate. For production use, it's recommended that you use a real certificate to avoid SSL warnings.

To generate a key and self-signed certificate, use the Java `keytool` command:
    
    keytool -genkey -alias tailstreamer -keyalg RSA

If you haven't yet created a keystore, you will be prompted for a keystore password before the certificate is created. After that, answer the questions that `keytool` asks you. The key and certificate are then created in your keystore.

# Configure TailStreamer
Open up your `tailstreamer.yml` file and add the following information to enable SSL:

    ssl:
        enable: true
        port: <SSL port>
        keystore: <path to keystore>
        keystorePassword: <keystore password>
        keystoreType: <keystore type, e.g. JKS>
        keyAlias: tailstreamer

* **SSL port**: Enter the port number to use for SSL connections, e.g. 443 or 8443
* **Path to keystore**: The path on disk to the keystore. This is usually in your home directory under $HOME/.keystore.
* **Keystore password**: The password you specified when creating the keystore.
* **Keystore type**: To see your keystore type, type `keytool -list`. The keystore type will be listed in the output.
* **Key alias**: This is the alias you used when creating the certificate.