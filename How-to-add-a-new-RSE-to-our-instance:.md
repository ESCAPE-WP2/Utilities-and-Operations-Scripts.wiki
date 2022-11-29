There are two methods:
1. Directly from Rucio CLI (rucio-admin methods). This is how ATLAS is doing it, if there´s any question contact Mario.
2. From CRIC. This is how we are doing it. The script that directly injects the data from CRIC to Rucio is [here](https://github.com/ESCAPE-WP2/Utilities-and-Operations-Scripts/tree/master/cric-rucio-sync) and we run it as a cron.
> Pros: "User-friendly" graphical interface.

> Cons: We should -at least- understand the basics of the script. Cric provides an user-friendly interface, but it is also hiding logic to the user - We should understand what we are doing and how we are doing things.

## Setup CRIC: Config RSE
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

## Setup CRIC: Config protocol
### Step 1: Create protocol
Go to the RSE and click on the `Create new protocol` button
* Service == res
* Name == NameRSE-protocol
* Favlour == protocol. S3==s3s
* Impl == Same than above
* Endpoint == Endpoint provided by the storage element admin
* Basepath == S3==`/bucketName` ; S3!==`/path`
* Object State == Active

Tip: If you go to Core > Storage Protocols you will see all the protocols, check them and select one using the same technology to follow as an example for other parameters.

### Step 2: Methods
For all the methods/activities (DELETE LAN, DELETE WAN, ...): Click on the `use a new protocol` button. Values:
* Protocol: The protocol you just created
* Activities: The activity you selected
* Rucio Priority: 1


## Specific setup for an S3 RSE
[Rucio Documentation](http://rucio.cern.ch/documentation/s3_rse_config/) for S3 RSEs.

For the CESNET RSE I followed this [documentation](https://du.cesnet.cz/en/navody/object_storage/cesnet_s3/start) in order to confirm that the configuration provided by the center was working as expected.

### Step 1: CRIC Attributes
Make sure that the `Impl` value is set to `rucio.rse.protocols.gfal.NoRename` as we explained before. Also verify that the `Verify Checksum` value is set to `False`. This is very important because when you accepted all the changes from the generic information of the RSE you don't see this variable, and things will not work without it. If you forgot to set it to `False` or just want to make sure about it's value just click on Edit and you will be able to see it.

### Step 2: CRIC Associated Params
Important: Following the Rucio documentation, when you read `RSE Attribute` means `Associated Param` on CRIC. Have this in mind because attribute on CRIC is what we have already configurated.

Specific Associated Params for an S3 RSE:
* `sign_url`: `s3`
* `skip_upload_stat`: `True`
* `strict_copy`: `True`
* `s3_url_style`: `path`

If you are working on the configuration without CRIC, don't forget to add:
* `verify_checksum`: `False`

Otherwise, from CRIC we have already configurated this through the CRIC attributes. **Important**: CRIC attributes have more priority than CRIC Associated Params. This means that if you set the `verify_checksum` Associated Param to `False` and leave it to `True` on the CRIC Attributes, `True` will be the final value)

### Step 3: Add the credentials to the rse-account config file
You need to provide the SE credentials to the Rucio server and daemons. For that, we have the rse-accounts.cfg and we are managing it through secrets. Add the credentials to both secrets (For daemons and server) following the format of the file, reapply the secret and restart the server.