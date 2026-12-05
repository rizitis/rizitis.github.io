## Verifying packages

Every package comes with a GPG signature (.asc) and a minisign
signature (.minisig2). Checking either one is enough.

### GPG

Get the key once from keys.openpgp.org:

    gpg --keyserver hkps://keys.openpgp.org --recv-keys 83A599D8E91630742706CD0E1463A5BD1FD92D7B

Then for each package:

    gpg --verify PACKAGE.txz.asc PACKAGE.txz

### minisign (post-quantum, needs minisign 2.0 or later)

    minisign -Vm PACKAGE.txz -P U0y84xSMkNdks+1lV7wi//V0p19KFUrDO++Fky4uUQP83e3aaRRVtNwP
