
```
SUBSC=4bxxxxxx-c9e0-40bb-xxxx-07a1axxxxxa
MYSQL=mysql
RG_NM=rg-my
AKS=aks-my


# start mysql
az mysql flexible-server start -n $MYSQL -g $RG_NM --subscription $SUBSC

# show mysql
az mysql flexible-server show -n $MYSQL -g $RG_NM --subscription $SUBSC

# stop mysql
az mysql flexible-server stop -n $MYSQL -g $RG_NM --subscription $SUBSC


# start aks
az aks start -n $AKS -g $RG_NM --subscription $SUBSC

# show aks
az aks show -n $AKS -g $RG_NM --subscription $SUBSC

# stop aks
az aks stop -n $AKS -g $RG_NM --subscription $SUBSC

```