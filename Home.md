Welcome to the mousetrap-3.17 wiki!

## Move branch to from wip/3.17.3 to wip/3.17.4

```
[1]$ git checkout wip/my-project
[2]$ git rebase --onto=wip/3.17.4 wip/3.17.3
[3]$ git push -f origin wip/my-project
```

[1] Checkout the branch you wan to move.
[2] Move your branch from wip/3.17.3 to wip/3.17.4
[3] Update origin.

Note that [3] requires a forced push (-f). That means others will need to pull their local tracking branches using the --rebase option.

```
$ git pull --rebase origin wip/my-project
```