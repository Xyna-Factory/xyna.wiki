= Create and Import keystore into xyna-factory =

== Requirement ==

You have die folollowing 3 files
* SSL_CERTIFICATE_KEY_FILE: SSL certificate key file (Fileformat: .key)
* SSL_CERTIFICATE_FILE: SSL certificate file (Fileformat: .crt)
* SSL_CA_CERTIFICATE_FILE: SSL ca crtificate file (Fileformat .crt)

== Export key, certificate and ca-certificate into a PKCS12 bundle ==

* SSL_CERTIFICATE_KEY_FILE: SSL certificate key file (Fileformat: .key)
* SSL_CERTIFICATE_FILE: SSL certificate file (Fileformat: .crt)
* SSL_CA_CERTIFICATE_FILE: SSL ca certificate file (Fileformat: .crt)
* PKCS12_BUNDLE_NAME: Name of the PKCS12 bundle
* PKCS12_BUNDLE_FILE: Filename of the created PKCS12 bundle (Fileformat: .p12)
* PKCS12_BUNDLE_PASSWORD: Password of the created PKCS12 bundle

  openssl pkcs12 -export -in ${SSL_CERTIFICATE_FILE} -inkey ${SSL_CERTIFICATE_KEY_FILE} -chain -CAfile ${SSL_CA_CERTIFICATE_FILE} -name ${PKCS12_BUNDLE_NAME} -out ${PKCS12_BUNDLE_FILE} -password pass:${PKCS12_BUNDLE_PASSWORD}

== Import the PKCS12 Bundle file into a java keystore ==

* PKCS12_BUNDLE_FILE: Filename of the PKCS12 bundle (Fileformat: .p12)
* PKCS12_BUNDLE_PASSWORD: Password of the PKCS12 bundle
* KEYSTORE_PASSSWORD: Password of the created keystore
* KEYSTORE_FILE: Filename of the created keystore (Fileformat: .jks)

  keytool -importkeystore -deststorepass ${KEYSTORE_PASSSWORD} -destkeystore ${KEYSTORE_FILE} -srcstorepass ${PKCS12_BUNDLE_PASSWORD} -srckeystore ${PKCS12_BUNDLE_FILE} -srcstoretype PKCS12 -noprompt
  keytool -v -list -keystore ${KEYSTORE_FILE} -storepass ${KEYSTORE_PASSSWORD}

== Import kava keystore into xyna-factory ==
* KEYSTORE_PASSSWORD: Password of the keystore
* KEYSTORE_FILE: Filename of the keystore (Fileformat: .jks)
* KEYSTORE_NAME:  Name of the imported keystore

  ./xynafactory.sh importkeystore -file ${KEYSTORE_FILE} -keystoretype java.security -name ${KEYSTORE_NAME} -importParameters passphrase=${KEYSTORE_PASSSWORD}
  ./xynafactory.sh listkeystores


= GuiHttp Application: Switch from http to https =
* GUI_HTTP_APP_VERSION: Version of the application GuiHttp (./xynafactory.sh listapplications -applicationName GuiHttp)
* KEYSTORE_NAME: Name of the keystore
* PORT: Parameter Port of the https trigger.
* SSL: Parameter ssl of the https trigger.

  ./xynafactory.sh stopapplication -applicationName GuiHttp -versionName ${GUI_HTTP_APP_VERSION}
  ./xynafactory.sh deploytrigger -applicationName GuiHttp -versionName ${GUI_HTTP_APP_VERSION} -triggerName Http -triggerInstanceName Https -startParameters port=${PORT} https=KEY_MGMT clientauth=none keystorename=${KEYSTORENAME} ssl=${SSL}
  ./xynafactory.sh undeployfilter -applicationName GuiHttp -versionName ${GUI_HTTP_APP_VERSION} -filterInstanceName H5XdevFilterinstance
  ./xynafactory.sh undeployfilter -applicationName GuiHttp -versionName ${GUI_HTTP_APP_VERSION} -filterInstanceName HttpIni
  ./xynafactory.sh deployfilter -applicationName GuiHttp -versionName ${GUI_HTTP_APP_VERSION} -filterName GUIHTTP -filterInstanceName HttpIni -triggerInstanceName Https
  ./xynafactory.sh deployfilter -applicationName GuiHttp -versionName ${GUI_HTTP_APP_VERSION} -filterName H5XdevFilter -filterInstanceName H5XdevFilterinstance -triggerInstanceName Https
  ./xynafactory.sh startapplication -applicationName GuiHttp -versionName ${GUI_HTTP_APP_VERSION}

= Apache (OS Ubuntu) =


== Rewrite-Rules ==
* PORT: Parameter Port of the https trigger.

Update /etc/apache2/sites-available/default-ssl.conf with the following content:
/etc/apache2/sites-available/default-ssl.conf


  SSLProxyVerify none
  SSLProxyCheckPeerCN off

  RewriteRule   "^modeller-api/(.*)$" "https://localhost:${PORT}/$1"  [P]



