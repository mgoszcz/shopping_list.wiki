Welcome to the shopping_list wiki!

1. Command
```
gitk
```

It will display to us gui with git log

We hover over the first of our committee which was created as first on the branch and read the number (marked in the example as red)



2. Command:  **git rebase**

From the first point we take the number (in our case it's **43** because so many commits were created) so finally rebase interactive command will look like this:
```
git rebase -i HEAD~43
```




3. Then new notepad window will appear




a) If first commit (from the top) is follow  our standard 

   **JIRA_STORY detailed description**

 Ex: CVBVIEWEPR-xxxx  Add new automated test tst_blabla

then leave a `pick ` as it is; if we want to change it then replace `pick `with  `r`



b)	For the rest of commits replace `pick` with  `f`


before changes:

```
pick f73a783b83 new troubleshooting test - first commit
pick 675903e06c Platform mixing introduced, another part of troubleshooting test done
pick 0d8ae1040f media location paths update
pick dd860c470d added new steps to troubleshooting
pick c28019a693 troubleshooting test ready
```

after changes: 

```
r f73a783b83 new troubleshooting test - first commit
f 675903e06c Platform mixin introduced, another part of troubleshooting test done
f 0d8ae1040f media location paths update
f dd860c470d added new steps to troubleshooting_rt
f c28019a693 troubleshooting_rt test ready
```

- if we will leave first commit with “`pick`”, then after saving and closing notepad rebase will start automatically

- if the first commit is set to `r`, then  after closing window the editor will appear again
but already with one committee that we want to overwrite.
Here  we type commit according to the standard


In the end we need to push commits with force flag (other wise git will ask us to do rebase)
```
git push --force-with-lease
```
# Borrowing changes from rel without using jenkins (or changes from another branch)


First, we need to have latest changes on base branch which we want to rebase  (I will do it for rel_8.1)

1. Go to rel_8.1

```
git checkout rel_8.1
```

2. Update latest changes

```
git pull 
```
or
```
git pull –-rebase
```


3. Go to branch which you want to update with rel changes 

```
git checkout  test_123
```

4. Do the update on your branch

```
git pull -–rebase origin  rel_8.1
```


5. Push with force to remote

```
git push --force-with-lease
```