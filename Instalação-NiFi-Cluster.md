Here's a concise guide on how to install a NiFi cluster with LDAP access:

### NiFi Installation
1. Edit the `/etc/hosts` file:
   ```
   vim /etc/hosts
   ```
   nifiteste01.local
   nifiteste02.local
   nifiteste02.local

2. Install JDK:
   ```
   yum install java-1.8.0-openjdk.x86_64
   ```

3. Download NiFi:
   ```
   wget https://dlcdn.apache.org/nifi/1.25.0/nifi-1.25.0-bin.zip
   ```

4. Unzip NiFi:
   ```
   unzip nifi-1.25.0-bin.zip
   ```

5. Move NiFi to `/opt/nifi`:
   ```
   mv nifi-1.25.0 /opt/nifi
   ```

6. Install DataFlow:
   ```
   /opt/nifi/bin/nifi.sh install dataflow
   ```

7. Edit `zookeeper.properties`:
   ```
   cd /opt/nifi/conf
   vim zookeeper.properties
   ```
   Add the following lines:
   ```
   server.1=nifiteste01.local:2888:3888;2181
   server.2=nifiteste02.local:2888:3888;2181
   server.3=nifiteste03.local:2888:3888;2181
   ```

8. Create Zookeeper MyID files:
   ```
   mkdir -p /opt/nifi/state/zookeeper
   echo 1 > /opt/nifi/state/zookeeper/myid
   echo 2 > /opt/nifi/state/zookeeper/myid
   echo 3 > /opt/nifi/state/zookeeper/myid
   ```

9. Encrypt:
   ```
   wget https://dlcdn.apache.org/nifi/1.25.0/nifi-toolkit-1.25.0-bin.zip
   ```

10. Edit `state-management.xml`:
    ```
    vim /opt/nifi/./conf/state-management.xml
    ```
    Add the following line:
    ```
    <property name="Connect String">nifiteste01.local:2181,nifiteste02.local:2181,nifiteste03.local:2181</property>
    ```

11. Generate Certificates:
    ```
    /opt/nifi-toolkit-1.25.0/bin/tls-toolkit.sh standalone -B <password> -C 'CN=nifiadmin,OU=NIFI' -n 'nifiteste01.local,nifiteste02.local,nifiteste03.local' -O -o /opt/nificerts/
    ```

12. Generate Password:
    ```
    ../bin/nifi.sh set-sensitive-properties-key <12-character-password>
    ```

13. Edit `nifi.properties`:
    ```
    cp nifi.properties nifi.properties.$(date '+%y-%m-%d').bkp
    cd /opt/nificerts/nifiteste0[1-3]
    cp -p * /opt/nifi/conf/
    vim nifi.properties
    ```
    Add/modify the following lines:
    ```
    nifi.state.management.embedded.zookeeper.start=true
    nifi.zookeeper.connect.string=nifiteste01.local:2181,nifiteste02.local:2181,nifiteste03.local:2181
    nifi.cluster.is.node=true
    nifi.cluster.node.address=dns0[1-3]  ## All Hosts
    nifi.cluster.node.protocol.port=9999
    nifi.remote.input.host=nifiteste01 ## Centralizer
    nifi.remote.input.socket.port=9998
    nifi.web.https.host=dns0[1–3]  ## "You should change it to your hostname on each node."
    nifi.cluster.protocol.is.secure=true
    #nifi.remote.input.secure=false
    #nifi.remote.input.http.enabled=false
    nifi.kerberos.krb5.file=/etc/krb5.conf
    ```

This guide provides step-by-step instructions for installing a NiFi cluster with LDAP access.