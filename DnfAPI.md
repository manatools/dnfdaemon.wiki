### Non public API
* Groups (dnf.comps.Group)
 * **mantatory_packages** property ([RhBug: 1079932](https://bugzilla.redhat.com/show_bug.cgi?id=1079932))
 * **default_packages** property ([RhBug: 1079932](https://bugzilla.redhat.com/show_bug.cgi?id=1079932))
 * **optional_packages** property ([RhBug: 1079932](https://bugzilla.redhat.com/show_bug.cgi?id=1079932))
* Base (dnf.Base)
 * **goal_parameters.allow_uninstall** property
 * **cleanExpireCache()**
 * install(pkg_spec, **reponame**) ([RhBug: 1073859](https://bugzilla.redhat.com/show_bug.cgi?id=1073859))
 * upgrade(pkg_spec, **reponame**) ([RhBug: 1073859](https://bugzilla.redhat.com/show_bug.cgi?id=1073859))
 * downgrade(pkg_spec, **reponame**) ([RhBug: 1073859](https://bugzilla.redhat.com/show_bug.cgi?id=1073859))
 * reinstall(pkg_spec, **reponame**) ([RhBug: 1073859](https://bugzilla.redhat.com/show_bug.cgi?id=1073859))
 * obsolete(pkg_spec, **reponame**) ([RhBug: 1073859](https://bugzilla.redhat.com/show_bug.cgi?id=1073859))
 * **install_local(path)** ([RhBug: 1079519](https://bugzilla.redhat.com/show_bug.cgi?id=1079519))
 * **history** property ([RhBug: 1079526](https://bugzilla.redhat.com/show_bug.cgi?id=1079526))
* Misc
 * setup the cachedir as non-root ([RhBug: 1062180](https://bugzilla.redhat.com/show_bug.cgi?id=1062180))
* rpm callback (dnf.yum.rpmtrans)
 * **TransactionDisplay** ([RhBug: 1080351](https://bugzilla.redhat.com/show_bug.cgi?id=1080351))

### Missing API
* UpdateInfo ([RhBug: 850912](https://bugzilla.redhat.com/show_bug.cgi?id=850912))
* Changelog ([RhBug: 1066867](https://bugzilla.redhat.com/show_bug.cgi?id=1066867))
* PkgTags
