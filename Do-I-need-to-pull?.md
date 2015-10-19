## Determining if you need to pull before push is fairly easy

Fetch origin via `git fetch origin`, then check how many changes are between you and origin `git rev-list HEAD...origin/master --count`. If the answer is 0, you are good to go. If not have a look if you would be happy with a pull:

```
git log HEAD..origin/master --oneline
```


