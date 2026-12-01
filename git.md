
       Q1- A teammate force-pushed over main, wiping out the last 6 hours of merged commits from three other engineers. Walk me through your recovery process ,
           and what has to be true for this to fully work?
       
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
