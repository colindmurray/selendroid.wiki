Project's documentation is located in the repository: https://github.com/selendroid/selendroid.io

Documentation is based on Twitter's bootstrap library and the [Awestruct](http://awestruct.org/) framework is used for creating static HTML sites.

After you have setup awestruct, you can generate the files locally via which makes them available under [http://localhost:4242](http://localhost:4242):

```
awestruct -s --force
```

If changes are looking fine, they can be pushed to the github-pages automatically via:

```
awestruct -P production --deploy
```