## 1. How to add a new RSE to our instance:
There are two methods:
1. Directly from Rucio CLI (rucio-admin methods). This is how ATLAS is doing it, if there´s any question contact Mario.
2. From CRIC. This is how we are doing it. The script that directly injects the data from CRIC to Rucio is [here](https://github.com/ESCAPE-WP2/Utilities-and-Operations-Scripts/tree/master/cric-rucio-sync) and we run it as a cron.
> Pros: "User-friendly" graphical interface.

> Cons: We should -at least- understand the basics of the script. Cric provides an user-friendly interface, but it is also hiding logic to the user - We should understand what we are doing and how we are doing things.

This documentation is based on [CRIC](https://escape-cric.cern.ch/) method.

### Step 1: ESCAPE - Create a new Site
* Site Name == RSE Name
* VO Name == `ESCAPE`
* State == `ACTIVE`

After this, go to List Resources - Sites and check that everything looks as you expect.

### Step 2: ESCAPE - Create a new Storage Unit
* Storage Unit Name == RSE Name
* ExperimentSite == The one you have just created
* Object State == `ACTIVE`

After this, go to List Resources - Storage Units and check that everything looks as you expect.

### Step 3: ESCAPE - Create a new RSE
* RSE Name == `RSE Name`
* Storage Unit == The one you have just created
* Storage resource == `res (res)`
* Deterministic == (*) Rucio concept!! `True | False`
* Volatile == `False`
* Verify Checksum == IMPORTANT FOR S3 RSE. S3==`False` ; S3!==`True`
* Impl == IMPORTANT FOR S3 RSE. S3==`rucio.rse.protocols.gfal.NoRename` ; S3!==`rucio.rse.protocols.gfal.Default`
* Object State == ACTIVE

After this, go to List Resources - RSEs and check that everything looks as you expect.

Now you can go to the Rucio CLI and run `list-rses` and you should be able to see the new RSE. Why? Thanks to the cric-rucio-sync cron that is pulling the data from CRIC and injecting it to the Rucio DB. Why you can't see the new RSE after running the command? Maybe because you need to wait, remember that the cron has an specific schedule; runs every 15m (*15).

You need to speak with the storage element, so what's missing now? The protocol.

### Step 1: CREATE PROTOCOL
Go to the RSE and click on the `Create new protocol` button
* Service == res
* Name == NameRSE-protocol
* Favlour == protocol. S3==s3s
* Impl == Same than above
* Endpoint == Endpoint provided by the storage element admin
* Basepath == S3==`/bucketName` ; S3!==`/path`
* Object State == Active

Tip, albaconsejito del dia: Core > Storage Protocols pa verlos todos, chequead que tienen y pillad ejemplos basados en la misma tecnologia

Paso 2: PARA CADA UNO DE LOS METODOS/ACTIVITIES: Usar el protocolo- Use new protocol button
Valores: el protocolo creado, 1-1, activity la que hayas marcado.

Yasta!!!
PERO si quieres aceptar tokens
Associated Params --> New param --> oidc_support == True


SI ES S3!!!! (http://rucio.cern.ch/documentation/s3_rse_config/)
PASO 1 ANTES DE ABRIR CRIC Y ANTES DE NADA!!!!!
Verificar que tienes acceso correcto, y que puedes leer y escribir (Esto lo deberiais haber probado en cualquier caso sea s3 o no, pero bueno)
- anades rse igual q explicamos antes, usamos CRIC en ESCAPE.
- Impl == rucio.rse.protocols.gfal.NoRename
- IMPORTANTISIMO!!! verify checksum FALSE. CUANDO CREEIS EL RSE, SINO LUEGO DESDE LA INFO NO SE VE Y OS VAIS A LIAR. SI OS HABEIS OLVIDADO, SIMPLEMENTE DADLE A EDITAR y lo seteais a False.
Configuracion generica ya estaria. Ahora cambios en los atributos!!!! (Atributos (Rucio)==Associated Params(CRIC) - lo digo pa que no os lie la doc. de rucio)
Pos ahora ya toca anadir atributos especificos de S3 -Associated Params en CRIC!!!
sign_url: s3
skip_upload_stat: True
verify_checksum: False - Esto si es mediante cric como ya he dicho 99 veces, se hace desde la config general de los atributos de CRIC
strict_copy: True
s3_url_style: path(default)  - "complejo" Se necesita mucha teoria para entenderlo. Pero basicamente poned el path default y si no funciona llorad a rucio

Paso 3: secreto rse-accounts.cfg
explicar bien en la doc
restart del server

Paso 4: 