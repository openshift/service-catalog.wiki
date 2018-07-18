# My notes (that may need additional commentary)

### Example rebase for v0.1.25 into openshift/service-catalog

1. Get latest code to merge from upstream (kubernetes-incubator)
```
$ git checkout -b v0.1.25-rebase
$ git fetch upstream
$ git fetch -t upstream
$ cp OWNERS OWNERS.RH
$ git merge v0.1.25
```

handle conflicts

---

2. Update renamed Makefile
```
$ git reset Makefile
$ git checkout Makefile
$ git log Makefile.sc #(for noticing potential additional patches (uncommon))
$ git show tags/v0.1.25:Makefile > Makefile.sc
```

3. Manually reapply build patch. There's probably a better way...

```
find . -name OWNERS -exec git rm -f '{}' +
mv OWNERS.RH OWNERS
```

4. Bump UPSTREAM-VERSION file

5. Make pull request
```
$ git commit
$ git push
$ hub pull-request -b openshift:master (make pull request)
```

6. Have PR merged via /lgtm

7. After merging, push release tag.

```
$ git checkout master
$ git pull
$ git tag v3.11.0-0.1.25
$ git push origin v3.11.0-0.1.25
```