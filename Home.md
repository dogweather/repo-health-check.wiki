# Source code repo project analyzer 

**Given a project, what's its management style? Do its maintainers want help? Do they _accept_ help?**


## Use Cases

* **A company** wants to see if all its projects are being managed similarly.
* **A developer looking for a library** wants to compare management styles of a few alternatives.
* **A developer thinking about contributing** to a project wants to know if it's worth it.
* **A job candidate wants to know** how a prospective employer manages their projects.


## Objectives

This will be a library which will be able to;

* Determine: does Project _want_ help?
* Determine: does Project _accept_ help?
* Rate a project:
  * Is it well managed?
    * (What exactly will this mean?)


## Automated Signals

Quantitative measurements which can determine _qualitative_ assessments.

* # of active branches
  * merged
  * unmerged
* # of stale branches
  * merged
  * unmerged
* # of open pull requests
  * proportion open:closed pull requests
  * aging of pull requests
* # of open issues
  * proportion open:closed issues
* # of stars
* # of forks
* # of subscribers
* ratio of # of tags to # of tags in use


### Intermediate Metrics

By using the raw signals listed above, we can calculate useful metrics. These metrics, then, will be the pieces that can form a judgement for the big questions.

* How quickly are PRs being merged and closed? I.e., "averaging 1 PR closed every three days." Based on closed PR's info.


### Other sources

* Code Climate score
* Travis CI passing


### See Also

* https://www.quora.com/If-a-GitHub-project-has-a-lot-of-forks-what-are-some-guidelines-for-choosing-the-right-one
* https://github.com/gorillamania/repo-health
* https://github.com/cfjedimaster/githubhealth
* https://github.com/github/pages-health-check


### Useful Tech

* [Hello.js OAuth](http://adodson.com/hello.js/)