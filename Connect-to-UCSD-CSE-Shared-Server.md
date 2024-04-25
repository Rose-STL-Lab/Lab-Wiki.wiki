## Connectivity to UCSD CSE server
- UCSD CSE server is accessible under UCSD intranet
- You may connect the server in three ways:
  1. First `ssh ubuntu@roselab1.ucsd.edu -p 10000` and then ssh to the server; See Slack-server for the private key
  2. Connect to UCSD VPN; See [here](https://blink.ucsd.edu/technology/network/connections/off-campus/VPN/) for the instruction
  3. Connect the [VMess](https://github.com/XTLS/Xray-core) proxy; See Slack-server for the link
- The server is restricted to access a few domains, excluding github.com and docker.io

- To connect to Github or other outside sites on the shared servers:
1. Add to your shell start-up script (enable http(s) proxy)

```
export http_proxy='http://localhost:1080/'
export https_proxy='http://localhost:1080/'
```

2. Setup in git global settings

```
git config --global http.proxy 127.0.0.1:1080
git config --global https.proxy 127.0.0.1:1080 
```

3. Add a line to `~/.ssh/config` (enable ssl proxy)

```
Host github.com
  ...
 ProxyCommand nc -X connect -x 127.0.0.1:1080 %h %p
```

4. In Jupyter notebook, use magic command

```
%env http_proxy http://localhost:1080/
%env https_proxy https://localhost:1080/
```
