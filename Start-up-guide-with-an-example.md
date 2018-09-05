init kerberos key
```
kinit -f <usr>@FNAL.GOV
<type your password>
```

login to the submitter node
```
ssh -Y -o "ServerAliveInterval 60" -AKX -l krbtgt/FNAL.GOV@FNAL.GOV <usr>@seaquestgpvm01.fnal.gov
```

cd to your workarea
```
cd /e906/app/users/<usr> 
```

source the setup macro

```
source /e906/app/users/yuhw/setup.sh
```


check out analysis repository
```
git clone https://github.com/E1039-Collaboration/seaquest-analysis.git
```


## How to run
```
cd <path-to-seaquest-analysis/HodoAccGap>
root -l Fun4HodoAccGap.C
```