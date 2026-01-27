Create an SSH key pair with the following requirements:

The name of the SSH key pair should be chiquito-kp

The key pair type must be rsa.

Creamos la key
```
ssh-keygen -t rsa -f chiquito-kp
```

Verificamos que se encuentre el par de keys creadas
```
ls -lah
```
Esto funciona de manera local, luego hay que exportar la public key para poder trabajar en AZ.

```
az sshkey create  --name datacenter-kp  --resource-group kml_rg_main-3e9785e27c0847c0  --public-key "@chiquito-kp.pub"
```

Azure a su vez te permite realizar al creacion de las key de manera que cuando te autenticas en la nube la private key queda en tu equipo y la public queda asociada en tu cuenta a tu grupo de recursos.

## Conectate con azure cli

```
az login
```

Ver grupos de recursos permitido (Resource Group)
```
az group list -o table
```

Name
-------------------------------------------
kml_rg_main-3e9785e27c0847c0

```
az sshkey create  --name chiquito-kp  --resource-group kml_rg_main-3e9785e27c0847c0
```

Verificamos que se haya creado correctamente

```
az sshkey list -o table
```

Name           Location  ResourceGroup
chiquito-kp westus    kml_rg_main-3e9785e27c0847c0

