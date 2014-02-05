to do a maven release one should run this command:

```
mvn source:jar javadoc:jar -P sign deploy
```

(you will be prompted for your gpg key passphrase)