Aufgabe 2: Finden sie Alle Zeilen in der angegeben Datei in den ``Königstochter`` oder ``Tochter`` vorkommt
```sh
grep -n -E "(Königst|T)ochter" Forschkoenig.txt
```

Aufgabe 3: Finden sie alle Nutzer die bash als login-shell nutzen in ``/etc/passwd``. Als root ausführen:
```sh
grep -n "bash" /etc/passwd
```

Aufgabe 4:
```sh
[bcdfghjklmnpqrstvwxyz]*a[bcdfghjklmnpqrstvwxyz]*e[bcdfghjklmnpqrstvwxyz]*i[bcdfghjklmnpqrstvwxyz]*o[bcdfghjklmnpqrstvwxyz]*u[bcdfghjklmnpqrstvwxyz]*
```