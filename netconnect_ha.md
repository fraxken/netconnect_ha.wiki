# Netconnect_ha class

To create a new instance if fairly simple : 

```perl
 my $HA_Manager = new core::netconnect_ha({
    localRobot => $LocalRobot,
    remoteRobot => $RemoteRobot,
    logger => $Logger,
    path => $SyncPath
});
```

So if you want you can custom the code to make your own mechanism with multiple net_connect ( ** why not ? ** ).

## API

#### getCFG()

API to retrieve and save locally in the storage directoy the local and remote net_connect cfg.

#### hydrateCFG(up,down)

Hydrate CFG (that mean merging the down cfg into the up cfg).

#### pushCFG(cfgName)

Push cfg to the local net_connect. (cfgName is the name of the cfg under the storage directory).

#### createSection(cfgHandler,sectionName)

Create a new section in the cfg.

#### HA_Activation()

Active the HA (AKA Hydrate & Push) with security checking.

#### HA_Disabling()

Disabling the HA (push backup cfg) with security checking.

#### checkRemoteNetconnect() 

Check the remote net_connect by retrieving the list_probes.