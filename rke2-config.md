
nlb-rke2-cp-329e4760ace55266.elb.eu-west-1.amazonaws.com


# 1. RKE2 kurulum betiğini indir ve çalıştır
curl -sfL https://get.rke2.io | sudo sh -

# 2. Cluster başlangıç konfigürasyonu (config.yaml) oluştur
sudo mkdir -p /etc/rancher/rke2/
cat <<EOF | sudo tee /etc/rancher/rke2/config.yaml
token: my-super-secret-cluster-token
tls-san:
  - nlb-rke2-cp-329e4760ace55266.elb.eu-west-1.amazonaws.com   # NLB DNS adını buraya yaz
  - 10.0.10.10
  - 10.0.20.10
  - 10.0.20.20
node-name: rke2-cp1
node-ip: 10.0.10.10
EOF

# 3. RKE2 servisini başlat (server = control plane)
sudo systemctl enable rke2-server
sudo systemctl start rke2-server

# 4. Cluster'ın ayağa kalkmasını bekle (1-2 dk)
sudo journalctl -u rke2-server -f   # logları izle, çıkmak için Ctrl+C

# Yöntem: Sembolik Link Oluşturmak
# 5. kubectl için kubeconfig’i kullanıcıya kopyala
# Kalıcı hale getirmek için (bash kullanıyorsanız)
echo 'export PATH=$PATH:/var/lib/rancher/rke2/bin' >> ~/.bashrc
source ~/.bashrc

# 6. Node'ları kontrol et
kubectl get nodes













# 1. RKE2 kurulum betiğini indir ve çalıştır
curl -sfL https://get.rke2.io | sudo sh -

sudo mkdir -p /etc/rancher/rke2/
cat <<EOF | sudo tee /etc/rancher/rke2/config.yaml
token: my-super-secret-cluster-token
server: https://10.0.10.10:9345
node-name: rke2-cp2
node-ip: 10.0.20.10
EOF

# 3. RKE2 servisini başlat (server = control plane)
sudo systemctl enable rke2-server
sudo systemctl start rke2-server

# 4. Cluster'ın ayağa kalkmasını bekle (1-2 dk)
sudo journalctl -u rke2-server -f   # logları izle, çıkmak için Ctrl+C

# 5. kubectl için kubeconfig’i kullanıcıya kopyala
# Kalıcı hale getirmek için (bash kullanıyorsanız)
echo 'export PATH=$PATH:/var/lib/rancher/rke2/bin' >> ~/.bashrc
source ~/.bashrc

# Yöntem: Sembolik Link Oluşturmak

# Eğer komutu /usr/local/bin gibi standart bir yere bağlamak istersen şu komutu çalıştırabilirsin:
sudo ln -s /var/lib/rancher/rke2/bin/kubectl /usr/local/bin/kubectl

# 6. Node'ları kontrol et
kubectl get nodes




Host rke2-bastion
    HostName        34.241.177.164
    User            ubuntu
    IdentityFile    ~/rke2-aws.pem
    ServerAliveInterval 60

Host cp1
    HostName        10.0.10.10    # örn: 10.0.2.10
    User            ubuntu
    IdentityFile    ~/rke2-aws.pem
    ProxyJump       rke2-bastion

Host cp2
    HostName        10.0.20.10    # örn: 10.0.2.10
    User            ubuntu
    IdentityFile    ~/rke2-aws.pem
    ProxyJump       rke2-bastion