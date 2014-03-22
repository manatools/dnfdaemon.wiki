### Non public API
* Groups (dnf.comps.Group)
 * **mantatory_packages** property
 * **default_packages** property
 * **optional_packages** property
* Base (dnf.Base)
 * **goal_parameters.allow_uninstall** property
 * **cleanExpireCache()**
 * install(pkg_spec, **reponame**)
 * upgrade(pkg_spec, **reponame**)
 * downgrade(pkg_spec, **reponame**)
 * reinstall(pkg_spec, **reponame**)
 * obsolete(pkg_spec, **reponame**)
 * **install_local(path)**
 * **history** property
* Misc
 * **dnf.conf.CliCache()**
 * **dnf.yum.parser.varReplace()**
* rpm callback (dnf.yum.rpmtrans)
 * **TransactionDisplay**

### Missing API
* UpdateInfo [RhBug : 850912](https://bugzilla.redhat.com/show_bug.cgi?id=850912)
* Changelog [RhBug : 1066867](https://bugzilla.redhat.com/show_bug.cgi?id=1066867)
* PkgTags
