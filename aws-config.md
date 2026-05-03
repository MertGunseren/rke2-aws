- user data:
```userdata
#!/bin/bash
# RKE2 Server 1 install
curl -sfL https://get.rke2.io | sudo sh -
systemctl enable rke2-server.service
systemctl start rke2-server.service

# kubectl için kolaylık
ln -s /var/lib/rancher/rke2/bin/kubectl /usr/local/bin/kubectl
```