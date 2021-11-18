### Method A

Currently Arrowhead community have the possibility to create only "self signed" certifications. See the tutorials:
* [Create Arrowhead Cloud Self Signed Certificate](documentation/certificates/create_cloud_certificate.pdf)
* [Create Arrowhead Client Self Signed Certificate](documentation/certificates/create_client_certificate.pdf)
* [Create Trust Store](documentation/certificates/create_trust_store.pdf)

### Method B

If you wish to generate all Certificates by a script, you can use the scripts in the [scripts/certificate_generation](scripts/certificate_generation) folder.

> **Note:** Basic scripting knowledge is required!

* lib_certs.sh - Certificate generation code
* mk_certs.sh - Usage example
* rm_certs.sh - Delete generated certs 

### Method C

You can also use the arrowhead script. For this barely any scripting knowledge is needed, just follow the instructions.

[Arrowhead scripts](documentation/deb-installer/DEBIAN-INSTALL.md#arrowhead-management-script).