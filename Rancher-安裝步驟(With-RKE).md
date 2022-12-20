Rancher文件建議裝三台，最小一台也可以   

硬體需求:   
建議: 4core、 8G   
最小: 2core、 4G   

1. 設定檔案權限
```
git clone https://github.com/dynasafe/Rancher-issues.git /tmp/Rancher-issues
chmod -R 707 /tmp/Rancher-issues/
cd /tmp/Rancher-issues/rancher-install-script/
```
2. 設定 install-config.yaml    
根據需求設定install-config.yaml的node IP，其他不用更動

3. 執行 1-env-prepare.sh
```
bash 1-env-prepare.sh
```

4. 以`user:docker`做公鑰交換
```
su - docker
ssh-keygen
ssh-copy-id docker@<all-node-ip>
ssh docker@<all-node-ip> "docker ps"
```

5. 安裝rke
```
bash /tmp/Rancher-issues/rancher-install-script/2-build-rke.sh
```

6. 安裝Rancher   
script第25行可以調整url
安裝完成必須要根據設定的url做連線
```
bash 3-manager-config.sh
```

7. 設定Hosts or DNS
```
<ip> rancher.cnsdomain.com
```