Install [Mongo](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/)
```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2930ADAE8CAF5059EE73BB4B58712A2291FA4AD5
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.6 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.6.list
sudo apt-get update
sudo apt-get install -y mongodb-org
```

Set mongo data dir to use local ephemeral disk (`/mnt` on VM)
```
sudo mkdir /mnt/ubuntu
sudo chown ubuntu /mnt/ubuntu
```
Edit `/etc/mongod.conf` and set 
```
# Where and how to store data.
storage:
  dbPath: /mnt/mongodb
  journal:
    enabled: true
```

Start Mongo
```
sudo service mongod start
```

Install GO
```
curl -O https://dl.google.com/go/go1.10.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.10.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin
```

Install Arachne
```
go install github.com/bmeg/arachne
```

Update to branch 
```
cd ~/go/src/github.com/bmeg/arachne/
git checkout v0.2
go get github.com/bmeg/arachne #get any new dependencies
```

Install swift-client
```
sudo apt-get install python-swiftclient
```

Download data (you will need openstack rc file)
```
. ~/CCC-openrc.sh
sudo mkdir /mnt/bmeg
sudo chown ubuntu /mnt/bmeg
cd /mnt/bmeg
swift download biostream -p protograph
```

Bulk Loader Script (bmeg_load.sh)
```
#!/bin/bash

DIR=$1

ARACHNE=$HOME/go/bin/arachne
DB=bmeg

$ARACHNE create $DB

for a in `find $DIR -name "*.Vertex.json" `; do
    echo $a
    $ARACHNE mongoload --graph $DB --vertex $a
done;

for a in `find $DIR -name "*.Edge.json" `; do
    echo $a
    $ARACHNE mongoload --graph $DB --edge $a
done;
```

Load the database
```
./bmeg_load.sh /mnt/bmeg/protograph/
```

Start the server
```
~/go/bin/arachne server --mongo localhost
```