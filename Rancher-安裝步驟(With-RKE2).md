RKE2以containerd作為runtime，最小需要2台(Master&Worker)

硬體需求:   
建議: 4core、 8G   
最小: 2core、 4G   

### RKE2 Master
1. 設定Hostname
```bash
hostnamectl set-hostname master.rancher.cnsdomain.com
```

2. 關閉防火牆
```bash
systemctl stop firewalld
systemctl disable firewalld
```

3. 建立設定檔案
```bash
mkdir -p /etc/rancher/rke2

cat <<EOF > /etc/rancher/rke2/config.yaml
token: rke2-token
tls-san:
  - "cnsdomain.com"
cluster-domain: "cnsdomain.com"
EOF
```

4. 執行安裝腳本
```bash
curl -sfL https://get.rke2.io | sh -
```

5. 啟動服務
```bash
systemctl enable rke2-server
systemctl start rke2-server
```

6. Kubernetes設定    
在./bashrc增加以下設定
```bash
export PATH=$PATH:/usr/local/bin:/var/lib/rancher/rke2/bin
export KUBECONFIG=/etc/rancher/rke2/rke2.yaml
export CRI_CONFIG_FILE=/var/lib/rancher/rke2/agent/etc/crictl.yaml

source <(kubectl completion bash)
```
套用.bashrc設定
```bash
source ~/.bashrc
```

### RKE2 Worker
1. 建立設定檔案   
需要將設定檔中`MASTER IP`填入Master IP或FQDN
```bash
mkdir -p /etc/rancher/rke2

cat <<EOF > /etc/rancher/rke2/config.yaml
token: rke2-token
server: https://<MASTER IP>:9345
tls-san:
  - "cnsdomain.com"
cluster-domain: "cnsdomain.com"
EOF
```

2. 執行安裝腳本
```bash
curl -sfL https://get.rke2.io | INSTALL_RKE2_TYPE="agent" sh 
```

3. 啟動服務
```bash
systemctl enable rke2-agent.service
systemctl start rke2-agent.service
```
如果服務無法啟動，執行`curl https://<MASTER IP>:9345`，確認是憑證、域名解析或是其他問題    
到Master上執行`kubectl get node`確認成功加入群集

### Rancher
1. 下載Rancher執行腳本
```bash
git clone https://github.com/dynasafe/Rancher-issues.git /tmp/Rancher-issues
chmod -R 707 /tmp/Rancher-issues/
cd /tmp/Rancher-issues/rancher-install-script/
```

2. 修改第25行url路徑後執行
```bash
yum install -y wget 

wget https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/ocp/stable/openshift-client-linux.tar.gz
tar zxvf openshift-client-linux.tar.gz
mv kubectl /usr/local/bin

bash /tmp/Rancher-issues/rancher-install-script/3-manager-config.sh
```