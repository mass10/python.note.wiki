##環境

- CentOS 6.5

##メモ

import ldap と書いて動くためには python-ldap というパッケージが必要だが

```
# easy_install python-ldap
```

でコケる場合がある。このときは openldap の関連ヘッダーが無いので

```
# yum install openldap-devel
```

でインストール。

```
Adding python-ldap 2.4.15 to easy-install.pth file

Installed /usr/lib/python2.6/site-packages/python_ldap-2.4.15-py2.6-linux-x86_64.egg
Processing dependencies for python-ldap
Finished processing dependencies for python-ldap
```
