# A sample of `git rebase`

### Assumption

* Sample branches' status



```php
            /--- commit1--- commit2     `feature-1`
           /
*----*----*    `develop`
           \
            \--- commitA --- commitB    `feature-A`
```

* The changes in `feature-1` and `feature-A` have no conflicts

### Do a rebase

#### Case 1: On `feature-A`, rebase `feature-1`

`$ git checkout feature-A`    
`$ git rebase feature-1`
> First, rewinding head to replay your work on top of it...    
> Applying: commitA   
> Applying: commitB

 * Then the commit will look like this:


```php
                                     /--- commitA --- commitB   `feature-A `
                                    /
            /--- commit1--- commit2   `feature-1`
           /
*----*----*   `develop`                   
```
