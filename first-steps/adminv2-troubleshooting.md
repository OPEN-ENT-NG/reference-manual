# Admin v2 - Troubleshooting

This document presents common admin v2 build issues and how to solve them

## Entcore or Ngx-ode-* no matching version found

Error:

```
npm ERR! code ETARGET
npm ERR! notarget No matching version found for ngx-ode-ui@~4.0.0-dev
npm ERR! notarget In most cases you or one of your dependencies are requesting
npm ERR! notarget a package version that doesn't exist.
npm ERR! A complete log of this run can be found in:
npm ERR!     /.npm/_logs/2022-02-08T14_16_36_349Z-debug.log
Build step 'Exécuter un script shell' marked build as failure
Finished: FAILURE
```

How to solve:

- Please delete the folder `node_modules` in `entcore/admin/src/main/ts/`
- If your branch is derived from `dev` branch please set the FRONT_TAG environment variable to the dev branch:

```
export FRONT_TAG=dev
```

- If your branch is derived from `next` branch please set the FRONT_TAG environment variable to the next branch:

```
export FRONT_TAG=next
``` 

