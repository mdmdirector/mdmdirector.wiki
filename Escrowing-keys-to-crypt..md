# Escrowing keys to Crypt-server.

[Crypt-Server](https://github.com/grahamgilbert/crypt-server) is a tool for securely storing secrets such as FileVault 2 recovery keys. It is made up of a client app, and a Django web app for storing the keys.

MdmDirector supports storing keys such as Device Lock keys to the Crypt-Server natively upon run so you have a record of any unlock keys if the device is recovered. 

To configure this you must pass the flag `escrowurl` with a suitable check-in endpoint such as 

```sh
escrowurl=https://crypt.company.com/checkin
```

PR's are welcome if you wish to add support for any other backends.   