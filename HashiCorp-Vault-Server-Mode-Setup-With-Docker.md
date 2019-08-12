The below procedure is only valid for Linux environments. Docker on Windows will require using Windows-styled paths to the mounted directory in env. variable parameter when running Docker-container (e.g. `C:\vault:/vault`) and granting Docker the necessary permissions to access the respective directory.

1) Create a directory to mount and a config directory in it. **DON'T USE SUDO** or else Vault will not be able to create its files in the mounted directory, won't function properly. Say your linux user name is `user` and you are located in the user's folder. 
```
mkdir vault
cd vault
mkdir config
cd config
```

2) Create a local configuration file. Say, you are in the directory `/home/user/vault/config`
```
nano local.json
```
The editor will open. Paste the following code, then press `Ctrl`+`X`, accept the saving request and the file name.
```
{  
   "ui":true,
   "listener":[  
      {  
         "tcp":{  
            "address":"0.0.0.0:8200",
            "tls_disable":1
         }
      }
   ],
   "storage":{  
      "file":{  
         "path":"/vault/data"
      }
   },
   "max_lease_ttl":"10h",
   "default_lease_ttl":"10h",
   "api_addr":"http://127.0.0.1:8200"
}
```

3) Start the Vault Docker image in server mode.
```
sudo docker run -d -p 8200:8200 -v /home/user/vault/:/vault --cap-add=IPC_LOCK vault server
```
4) Find the hash of the Vault container using `sudo docker ps`

5) Enter the Vault container by using the following command. Say the hash code is `9g4f51y644ab`
```
sudo docker exec -it 9g4f51y644ab /bin/sh
```

6) Inside the container set the Vault address variable so that you could use Vault CLI.
```
export VAULT_ADDR='http://127.0.0.1:8200'
```

7) Intitialize the Vault. The operation should result in the printout of the Vault root token and the unseal keys. Save them **THEY WILL NEVER BE SHOWN TO YOU AGAIN**. Store them separately.
```
vault operator init
```

8) Use the unseal keys to unseal the Vault by executing the following command three times consecutively and supplying the unseal keys in the order they were shown at the init stage of Vault.
```
vault operator unseal 
```

9) Type `exit` to exit the container and check if Vault is visible to you and running properly. Make sure the following response from Vault is sent `{"initialized":true}`.
```
curl http://127.0.0.1:8200/v1/sys/init 
```