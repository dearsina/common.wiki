Switch to Google's DNS servers to avoid issues with Linode/Akamai's DNS servers:
```
sudo resolvectl dns eth0 8.8.8.8 8.8.4.4
sudo systemctl restart systemd-resolved
```
