

#### Steps used by Phil to set up a SOLR example.

1. Get the IP address of boot2docker

        $ boot2docker ip
        192.168.59.103              <-- remember this

1. Start a docker container.

        $ docker run -

1. Log in to the SOLR container.

        $ docker exec ZZZZZ /bin/bash

1. Load example data.

        $ cd /opt/solr
        $ bin/solr create -c philcal
        $ bin/post -c philcal example/exampledocs/*.json

1. Run a search in your browser. For example http://192.168.59.103:8983/solr/philcal/select?q=Greek. Replace the IP address as required, to match the boot2docker ip noted in step 1.

