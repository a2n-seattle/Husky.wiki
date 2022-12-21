This is the merging strategy of branches in this repo.

```
dev/yauj                  /<branch off from master>---<feature enhancement>---<merge request to master>\----------------------------/<pull latest master>---------------------------------------
master      <Init Commit>-------------------------------------------------------------------------------\<request merged from jyau>-------------------------------------------------------------
master/x32-2-mixers       \<branch off from master>---<change constants>------------------------------------------------------------\<auto merge from master>-----------------------------------
  prod/gp-seattle-x32                                                    \<branch off from x32-2-mixers>---<change default config>----------------------------\<auto merge from x32-2-mixers>---
master/x32                \<branch off from master>---<change constants>------------------------------------------------------------\<auto merge from master>-----------------------------------
master/xr18               \<branch off from master>---<change constants>------------------------------------------------------------\<auto merge from master>-----------------------------------
  prod/gp-seattle-xr18                                                   \<branch off from xr18>-----------<change default config>----------------------------\<auto merge from xr18>-----------
```

`master` is the main branch of the repo.

`master/x32-2-mixers` is the master branch for the version of the app that supports separate FOH and IEM mixers. This branch should be essentially equal to `master`. The `master` branch will be merged in when the `push production` action is called from GitHub.

`master/x32` is the master branch for the version of the app that works with a single X32 (or M32) mixer. The `foh` and `iem` tags still exists for osc commands on the backend, but both will just default to the single IP address. The `master` branch will be merged in when the `push production` action is called from GitHub.

`master/xr18` is the master branch for the version of the app that works with a single XR18 (or XR16 or XR12 or X18) mixer. These mixers operate off of a different OSC port (10024 instead of 10023), so a different branch is needed. The `master` branch will be merged in when the `push production` action is called from GitHub.

`prod/gp-seattle-x32` and `prod/gp-seattle-xr18` are examples of production branches. These are branched off of the different desired master branches, in this case `x32-2-mixers` and `xr18` respectively. *You should only need to change the `config` file to get the app operational for your use case.* These are added in the config for the `push production` job, so that new changes on the master branches will be merged into these production branches. **DO NOT MERGE FROM PRODUCTION BRANCHES INTO MASTER.** That will merge in undesired behavior changes into master that will break other branches. If you want to, you can directly merge from a development branch into a production branch for testing purposes, then make the merge request to master after feature seems to work.

`dev/yauj` is an example of a development branch in the repo. Development branches are branched off from master. Name of the branch should be equal to the username of the developer. To push enhancements, a merge request will be made from development branches to `master`. Once merge request is approved, the change will be merged into `master`. The developer should periodically pull the latest from `master`.