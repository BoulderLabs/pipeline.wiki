![open_source_collaboration_workflow.png](http://jdimatteo.github.io/images/open_source_collaboration_workflow.png)

### Example Hello World github usage

Bar will update hello.py, and Foo will code review it.

1. issue created with objective
    * e.g. Foo opens the [HelloWorld github repo page](https://github.com/FooBar11112222/HelloWorld), clicks [Issues](https://github.com/FooBar11112222/HelloWorld/issues), and then [New Issue](https://github.com/FooBar11112222/HelloWorld/issues/new)
![NewIssue.png](http://jdimatteo.github.io/images/NewIssue.png)
2. issue assignee creates feature branch or fork from master (branch preferred)
    * e.g. Bar [creates a branch](https://github.com/blog/1377-create-and-delete-branches)
![CreateBranch.png](http://jdimatteo.github.io/images/CreateBranch.png)
3. objective completed in branch, and test plan added to issue (and verified passing, and ideally added to automated regression suite)
```none
bash-3.2$ git clone -b greet-user https://github.com/FooBar11112222/HelloWorld.git
Cloning into 'HelloWorld'...
remote: Counting objects: 7, done.
remote: Compressing objects: 100% (6/6), done.
remote: Total 7 (delta 1), reused 3 (delta 0)
Unpacking objects: 100% (7/7), done.
bash-3.2$ git remote -v
fatal: Not a git repository (or any of the parent directories): .git
bash-3.2$ cd HelloWorld/
bash-3.2$ git remote -v
origin	https://github.com/FooBar11112222/HelloWorld.git (fetch)
origin	https://github.com/FooBar11112222/HelloWorld.git (push)
bash-3.2$ git branch
* greet-user
bash-3.2$ 
```
4. branch synced with master, automated regression tests confirmed passing, and merge request created
5. peer code review (code reviewer or other peer also verifies testing passes, e.g. by adding comment "test passes")
6. assignee responds to peer comments (usually with further commits, and re-syncing with master if significant time elapsing),  repeat prior step
7. assignee merges branch with master when code reviewer gives the go ahead (e.g. with a comment "merge it")
8. Jenkins GUI wrapper jobs (and anything else using master) automatically uses updated master

### Objectives
* stable and usable master branch
* code review and testing so that master branch code is understandable and of high quality
* someone other than original developer verifying test plan passes
* as simple a a process as could possibly work (with the understanding that it can be made more complicated as needed)

### Prior Drafts
* initial diagram, more complicated than current draft, with stable master but named release branch for a dedicated testing phase:
![open_source_collaboration_workflow_with_release_phase.png](http://jdimatteo.github.io/images/open_source_collaboration_workflow_with_release_phase.png)

### References
* http://scottchacon.com/2011/08/31/github-flow.html
* https://github.com/blog/1557-github-flow-in-the-browser
* https://help.github.com/articles/how-do-i-set-up-a-team
* http://nvie.com/posts/a-successful-git-branching-model/
* [Version Control with Git](http://www.amazon.com/Version-Control-Git-collaborative-development/dp/1449316387)