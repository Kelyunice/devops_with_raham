
       Q1- A teammate force-pushed over main, wiping out the last 6 hours of merged commits from three other engineers. Walk me through your recovery process ,
           and what has to be true for this to fully work?

           immediately lock the branch(branch protection or temprary block) to stop further pushes. Recover hinges on reflog: anyone who had the old main checked 
           out locally still has the pre-force-push commit in their own reflog, so 'git reflog' plus 'git reset --hard <old-hash> on any teammate's machine,
           followed by a corrected force-push, restores it. This only works if at least one collaborator's local reflog or remote-tracking ref still references 
           the lost commit before Git's garbage collector reclaims it.
       
           git reflog = Find previous commit positions. Records where your Git HEAD and branch references have previously pointed.
           Recovery hinges on reflog	= Means recovery often depends on finding the previous commit in the reflog
           Pre-force-push commit = Your backup recovery point. he commit your branch pointed to before you ran git push --force.
                                    Always do a backup before a force push = git branch backup-before-force-push
           git reset --hard = Restore your branch and files to a previous commit. Moves your current branch to a specified commit and resets tracked files to match it.
                              helps recover a commit

           git gc = Clean up unnecessary Git data. Cleans up unreachable Git objects and old data that Git no longer needs.

        Q2- Two of your senior engineers strongly disagree on rebase-vs-merge policy and it's stalling a team decision. As the tech lead, how do you actually resolve this? 
            Reframe the debate around the team's actual constarints. History readability needs, force-push coordination overhead, team size and distribution rather 
            than personal preference. Since both approaches are legitimate depending on context. Make a time-boxed decision, document the reasoning so it isn't 
            relitigated every sprint, and treat it as a reversible: commit to revisiting it after a set period if it's genuinely causing measurable pain, rather 
            than letting the disagreement block the team indefinitely.

       Q3- Your CI/CD pipeline auto-deploys on merge to main. Someone accidentally merged a broken PR that's now live in production, and 10 more commits have 
           landed on main since. How do you undo just the bad change without reverting everything after it?


           Use 'git revert' targeting just the bad commit (or merge commit, with -m 1 to specify the mainline parent), which creates a new commit undoing 
           only that change while leaving everything after in intact. If later commits depend on the bad change's API , a plain revert will conflict, so you'd need 
           to manually reconcile those dependents in the revert commit itself rather than reverting them too.







