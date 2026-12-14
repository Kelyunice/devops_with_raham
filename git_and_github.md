
                         PRODUCTION INCIDENTS AND EMERGENCY RECOVERY
           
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


       Q4- A rebase gone wrong on a shared release branch has caused 15 engineers' local branches to diverge widely from origin. What's your recovery plan for 
            the team, not just for yourself?

           Restore the release branch to its correct pre-rebase state on the remote using reflog from whoever has it, then broadcast clear instructions: everyone
           should NOT attempt to merge or rebase their local divergent copies, but instaed backup any local unpushed work to a temp branch and hard-reset their 
           local branch to match the corrected remote. Trying to reconcile 15 individually diverged histories manually is far riskier than a coordinated reset.

       Q5- During an incident, you need to deploy a hotfix but your CI is blocked because main has an unrelated failing test from someone's else's merge. 
           How do you get the fix out safely without disabling CI checks entirely?

          Branch the hotfix off the last known-good commit(before the broken merge) rather than off current main, run it through CI on that base, and deploy
          directly from that branch or tag-bypassing the broken main temporarily. In parallel , fix or revert the unrelated failure on main so it's unblocked
          for everyone else, rather than disabling required status checks org-wide, which would remove the safety net for other in-flight changes too.

       Q6- A large PR was merged with 'squash and merge' , and now you discover it introduced a critical bug-but 50 commits have landed on top of its since,
             several depending on its API. How do you approach fixing this?

          Since it's squashed into one commit, you cannot selectively unwind parts of it- you're choosing between a full revert (breaking the 50 dependent commits,
          requiring cascading fixes) or a forward-fix that patches the specific buy in place without touching the API surface others now rely on. In practice, 
          a targeted forward -fix is almost always safer at this point than reverting into a tangle of dependent commits.


              1. Loss of commit history: All individual commits from the feature branch are combined into one commit, so you lose the detailed history of changes.
              2. Difficult debugging: It becomes harder to identify which individual commit introduced a bug because the original commits are no longer visible
                  in the main branch history.
              3. Less traceability: You cannot easily see who made each individual change within the squashed commit.
              4. Difficult collaboration: If developers share the same feature branch, squash and merge can sometimes make future merging more complicated.
          
                       In simple terms, friend:
                    Squash and merge gives you a cleaner Git history, but the disadvantage is that you lose the details of individual commits.

       Q7- You're debugging a prod incident and need to know exactly what code was deployed at 3:14 AM last Tuesday, but tags are only cut at release time, 
           not per-deploy. How do you reconstruct this?

           If the the CI/CD pipeline records the deployed commit SHA in deployment logs or an artifact registry, that's the ground truth-cross-reference the
           deploy timestamp against those logs rather than trying to infer it from Git history alone. This is also the argument for tagging or annotating every
           prod deploy automatically in the pipeline, precisely so this reconstruction doesn't require guesswork.
               ===============================================================================================================================
                      BRANCHING STRATEGY AND TEAM-SCALE TRADE-OFFS


       Q8- You're joining a 60 engineer org still using long-lived Git Flow branches, causing painful merge weeks before each release. How would you make 
           the case for moving to trunk-based development, and what would you need in place first?

          The case is quantifiable: measure current integration pain-merge conflict frequency, time-to-merge, release-week incident rate-and show trunk-based 
          dev short-lived branches reduce divergence. But it's not just a branch changing: you need robust CI gating every merge, feature flags to decouple 
          deploy from release, and enough automated test coverage that merging directly to main daily doesn't itself become risky. Migrating branching 
          strategy without those prerequisites just moves the pain elsewhere.

                    1.  Long-lived Git branches
                            These are branches that stay separate from the main branch (main or master) for a long time, sometimes weeks or months.
                               Example:
                      - Developer A works on a development branch.
                      - Developer B works on a feature branch.
                      - They merge their branches into main later.
                               Disadvantages:
                      - Merge conflicts become more frequent.
                      - Integration becomes difficult because branches move far away from the main branch.
                      - Bugs can be discovered late.
                      - Developers may duplicate work
                
                  2. Trunk-based development
                          Developers work on small changes and frequently merge them into one main branch (the trunk).
                          Example:
                     - Developer A creates a small feature branch.
                     - Developer B creates another small feature branch.
                     - Both merge their changes into main quickly, often within a day.
                          Advantages:
                     - Fewer merge conflicts.
                     - Faster integration.
                     - Bugs are detected earlier.
                     - Easier collaboration.

       Q9- Your org has 100 microservices repos. Would you ever justify a monorepo migration, and what would actually change operationally, not just 
           structurally?

           It's justified when cross-service atomic changes (like a shared API contract update touching a dozen services) are frequent and painful to coordinate
           across separate repos and separate PRs/releases. Operationally, though , it demands investment in tooling most teams underestimate-sparse checkout or
           partial clone so engineers aren't downloading the whole codebase, path-based CI so a change to one service doesn't trigger every service's pipeline,
           and CODEOWNERS -based access control to replace repo-level permission boundaries.

       Q10- A hotfix needs to go through 3 different currently-supported release branches, without triple-implementing it

           Implement the fix once on the oldest affected release branch (or a dedicated hotfix branch off it) , then use 'git cherry-pick' to aplly that same 
           commit onto the other release branches, resolving any branch-specific conflicts individually. This keeps the actual logic change authored once 
           while adapting only what differs per branch


                   Git cherry-picking is mostly needed when you want to copy a specific commit from one branch to another without merging the entire branch.
                       Common situations:
               - Hotfixes: You fixed a bug on one branch and need the same fix on another branch.
               - Selective changes: You want only one particular commit from a feature branch, not all its changes.
               - Release branches: You want to apply a specific fix to an older production release.
               - Avoid unnecessary changes: You don't want to merge unfinished work from another branch.
                       Example:
               - You are working on feature branch.
               - You fix a security bug and commit it.
               - Your main branch also needs that fix.
               - Instead of merging the entire feature branch, you cherry-pick only that commit into main.
                    Command: cherry-pick <commit-hash>
           

       Q11- How do you handle a situation where 2 teams need different branch protection strictness on the same monorepo-one wants "requires 2", another 
             is fine with 1 reviewer?

            Github's branch protection is repo/branch-scoped, not path-scoped by default, so this typically requires a CODEOWNER"S-driven review 
            requirement combined with "Require review from Code Owners" -mapping each team's paths to their own reviewer group with a review-count policy
            enforced by convention, or splitting into separate repos if truly independent governance is required at the platform level.


        Q12- How would you structure Git tags and branches to support both continuous deployment to staging and quarterly gated release to enterprise 
             customers from the same codebase?

             Trunk-based dev with every merge to main auto deploying to staging, combines with cutting a release branch and annotated version tag at
             each quaterly release point for the enterprise-gated build-patches to that specific release get cherry-picked onto the release branch 
             rather than requiring a full re-lease from trunk.
   ==============================================================================================================
                  HISTORY REWRITING AT SCALE
                  
   
        Q13- How would you safely change every commit's author email in history (e.g after a company email migration) without breaking GPG-signed 
            commits that already exist?

            Rewriting a signed commit invalidates it's signature, since the signature covers the commit's content including author info-there's no way 
            to preserve validity while changing the email. The realistic approach is to accept that historical signed commits will show as unsigned/invalid 
            post-rewrite, document why, and ensure the mapping (via mailmap file, which doesn't rewrite history at all) is used instead wherever signature 
            preservation actually matters.

        Q14- What's the actual mechanism by which BFG REPO-cleaner is faster than 'git filter-branch' for large history rewrites?

            BFG works directly on packed Git objects in a single pass targeting specific patterns(file names, sizes, or text blobs) without checking out 
            and rewriting the tree commit-by-commit through a shell process like filter-branch does. This targeted, low-level approach avoids filter-branch's
            per-commit overhead, often making it an order of magnitude faster for blob-removal-style cleanups specifically>


        Q15- Explain why 'git reset --hard' on a shared branch is fundamentally different in blast radius from an equivalent 'git filter-repo' operation, 
             even though both 'rewrite' something.

            Git reset --hard just moves a branch pointer to a different existing commit. the commits it removes from the branch still exist as objects and 
            are trivailly recoverable via reflog by anyone with the right hash. Git filter-repo actually rewrites the content of every affected commit, 
            generating entirely new commit objects with new hashes across potentially the whole history-recovery isn't a simple pointer move, it requires
            the pre-rewrite repository state to exist somewhere ( a backup or another clone)
       ==============================================================================================================
                         GIT INTERNALS UNDER PRESSURE
       

        Q16- Explain exactly what happens at the object level when you run 'git commit-amend'. 
             what's created?
             What's orphaned , and what still references the old commit?

             A brand-new commit object is created with the amended tree/message/parent, and the branch ref is updated to point it. The original commit 
             oblect isn't deleted. It becoes unreachable from any ref except the reflog, which still records it, so it's recoverable until garbage-collected.
             Nothing else in the repository automatically updates ro reference the new commit, anyone who already had the old commit locally now has a diverged history.

        Q17- Under what circumstances can a Git repo have data corruption, and how would 'git fsck' help you diagnose it?

             Corruption can occur from disk failures, interrupted writes during a crash mid-operation, filesystem bugs, or manual tampering with objects in .git. 
             Git fsck walks the object graph checking hash integrity and dangling/missing references, surfacing broken links or object whose content doesn't
             match their hash. The diagnostic step before attempting any repair or restore-from-backup.

        Q18- Explain why 'git clone --mirror' produces a fundamentally different repository than a normal clone, and when you'd need it?

             A mirror clone copies every ref exactly as-is, including all remote-tracking branches as regular branches, and without setting up a working directory.                      Essentially a byte-for-byte replica suitable for full backups or migrating a repository to a new host. A normal clone sets up a single local branch 
             tracking the default remote branch and a working directory for actual development, which is a very different, much smaller subset of the original refs.
         ==============================================================================================
                       MERGE AND REBASE CONFLICTS EDGE CASES

                 

        Q19- You get a merge conflict where the file shows as conflicted, but there are no conflict markers visible when you open it. What's likely going on?

             This usually means it's a binary file conflict, or a file where .gitattributes defines a custom merge driver. Git can't insert text conflict markers
             into binary content, so it just flags the file as conflicted and leaves both versions accessible via 'git show :2:file' and ':3:file' (ours/theirs)
             for you to manually choose or merge outside Git's normal text-conflict flow.

       Q20- What's a 'conflict of conflicts' scenario during a multi-commit rebase, and what;s your strategy for handling it efficiently instead of resolving 
            each commit's conflict from scratch?

            It's when the same lines conflict repeatedly across several commits being replayed in sequence, forcing you to resolve essentially the same conflict
            multiple times as the rebase pauses at each one. Using 'git rebase --rerere autoupdate' with rerere (reuse recorded resolution0 enabled lets Git
            remember how you resolved the first occurrence and automatically apply the same resolution to subsequent identical conflicts

            git config --global rerere.enabled true

            git rebase --rerere-autoupdate main

               - rebase = Reapply commits on a new base.
               - rerere = Remember previous conflict resolutions.
               - autoupdate = Automatically stage reused resolutions.

        Q21- Why can 'git merge --no-ff' produce a different, sometimes confusing result compared to a regular fast-forwardable merge, even when there's no 
             actual conflict?

             --no-ff forces a merge commit even when a fast-forward was possible, meaning the resulting history explicitly shows the branch and merge point 
             rather than a flat, linear sequence - this is often desirable for traceable, but engineers expecting a silent. invisible fast-forward can be 
             confused to suddenly see a merge commit and a slightly different graph shape than they anticipated

        Q22- During a three-way merge, what does Git actually compute to decide what count's as "a change' worth flagging as a conflict, versus safely
             auto-merging?

             Git compares each side's version against the common ancestor (merge base) line by line. If only one side changed a given region relative to
             the ancestor, it auto-applies that side's change. If both sides changed the same region differently, that's flagged as a conflict. This is
             why unrelated changes to different parts of the same file almost always merge cleanly, while overlapping edits don't.
   ===============================================================================================

                  MONOREPO AND LARGE-SCALE REPO MANAGEMNT

        Q23- Explain the trade-off between a monorepo with strict CODEOWNERS-based access control versus fully separate repos with real permission boundaries.

             CODEOWNERS enforces review requirements per path but doesn't actually prevent someone with repo write access from reading or modifying code 
             outside their team's area. It's a review gate, not a security boundary. separate repos give real, enforceable read/write permission boundaries 
             at the platform level, which matters when teams need genuine confidentiality between codebases, not just organized review routing.

        Q24- A monorepo's CI takes 45 minutes because it always builds everything. How would you diagnose whether the fix is caching, parallelization, or 
             fundamentally rethinking the build gragh?

             First profile where the 45 minute actually goes-if it's mostly redundant recompilation of unchnaged modules, caching (like remote build caching
             keyed by content hash) is the fix, if it's serial execution of independent, already-fast steps, parallelization across more runners helps, but if
             unrelated changes routine trigger full rebuilds because the build graph doesn't track fine-grained dependencies, no amount of caching or 
             parallelilism fixes the underlying problem. You need a build system that understangs the actual dependency graph, like Bazel.

         Q25- How would you enforce that a change to a shared library in a monorepo automatically runs the test suites of every consuming service, without 
             running every service's test on every unrelated change?

             This requires a dependency aware CI system, either a purpose-built build tool with an explicit dependency graph, or a CI configuration that
             maintains a manually- or tool-generated map of which paths' changes should trigger which downstream test suites, so 'affected tests' are 
             computed per-PR rather than statically defined per folder.

         Q26- Your GitHub Actions workflow needs to deploy to prod but must never run for external contributions'  forked-repo pull requests, for security
             reasons. How do you architect that safely?

             Use the standard 'pull_request' trigger (not 'pull_request') for anything running untrusted forked code, since it runs with read-only, 
             no-secrets permissions by default for fork PRs. Gate the actual deploy job behind a GitHub Env requiring manual approval, and/or split 
             the workflow so build/test runs on 'pull_request' while deploy only triggers on 'push' to main after merge, ensuring forked PR code never 
             has a path to production credentials.
       ==========================================================================================

            CI/CD and HITHUB ACTIONS AT SCALE

            Q - your Github Actions workflow needs to deploy to prod but must never run for external contributors' forked-repo pull requests,
               for security reasons. How do you architect that safely? Engineering Manager (8+ yrs)

               Use the standard 'pull_request' trigger (not 'pull_request-target') for anything running untrusted forked code, since it runs with 
               read-only, no-secrets permission by default for forked PRs. Gate the actual deploy job behind a GitHub Environment requiring manual
               approval, and/or split the workflow so build/test runs on 'pull_request' while deploy only triggers on "push' to main after merge 
               ensuring forked PR code never has a path to production credentials
       
         Q27- Explain the actual security risk of the 'pull_request_target' trigger in GitHub Actions, and when it's still the right tool despite that risk.

             'Pull_request_target' runs in the context of the base repo with full access to its secrets, but can be configured to check out the fork's 
             PR code. Meaning if you naively run that untrusted code with secrets available, a maliciuos fork PR canexfiltrate them. It's still the right 
             tool for cases like adding a label or comment to PRs from forks ( using the base repo's token, without ever executing the fork's code) , as 
             long as you never check and execute untrusted PR content within that trigger context.

         Q28- A GitHub Actions workflow uses a third-party action pinned to a branch tag like '@v2' instead of a commit SHA. What's the real supply-chain
             risk here?

             A mutable tag like'@v2' can be silently updated by the action's maintainer (or an attacker who compromises their account) to point to different,
             potentially malicious code, and your workflow would pull it in automatically on the next run with no review. Pinning to an immutable commit 
             SHA guarantees the exact code that runs, regardless of what the tag later points to, which is the recommended supply-chain-safe practice.

         Q29- How would you design a GitHub Actions setup to safely run integration tests requiring cloud credentials, without exposing those credentials 
             to any workflow triggered by a fork?

             Store the credentials as env-scoped secrets tied to a GitHub Env with required reviewers or restricted to specific branches, since en secrets
             aren't available to workflows triggered from forks by default. Alternatively, use short-lived, scoped cloud credentials via OIDC federation 
             (e.g AWSs GitHub OICD provider0 issued per-run instead of long-lived static secrets, minimizing blast radius even if something des leak.


         Q30- Your org has 200 repos each duplicating similar CI logic. How would you centralize this using reusable workflows or composite actions, and 
             what are the trade-offs?

             Reusable workflows 9called via 'workflow_call'0 centralize entire job sequences and are best for standardizing whole pipelines, while composite
             actions bundle a handful of steps for reuse within a job- both live in a central other workflows reference by a tag or SHA. the trade-off is 
             a single point of failure/change: a bug in the shared workflow can break CI across all 200 repos simultaneously, so it needs its own careful 
             versioning and testing discipline before wide rollout.

         Q31- what's the difference between GitHub Environment and repo-level secrets for controlling deployment access, and why would a mature org
             need both?

             Repo-level secrets are available to any workflow in the repo with no extra gating. GitHub environments let you scope secrets to a specific 
             deployment target (like 'prod') and add protection rules -required reviewers , wait timers, branch restrictions-so even a workflow that 
             could technically deploy can't actually use prod secrets without passing that gate. A mature org uses env-scoped secretes for anything
             sensitive and reserves repo-level secrets for genuinely non-sensitive, universally-needed values.

         Q32- How would you set up required approvals such that prod deploys need sign-off from someone other than the PR author, enforced at the 
             platform level, not just by convention?

             Enable 'Require review from code Owner' combined with GitHub's setting to dismiss stale approvals and disallow the Pr author's won 
             approval from counting, and pair this with a required env reviewer on the deploy job itself so even if code review is somehow bypassed,
             the deploy step has its own independent required-approval gate that can't be self-approved

                      PR approval gate: Checks the code before merging. ( under setting==>>branches==>> classic branch protection)
                      Deployment approval gate: Checks before deploying to production. (setting ==>> env==>> new env==>> name of env==>>configure)
                         
                          include this stage in the workflow
         Q33- Explain a realistic scenario where GitHub Actions' caching mechanism can cause a subtly broken build to pass CI repeatedly.

             If a dependency lockfile changes in a way that should invalidate the cache but the cache key doesn't account for that specific 
             change( e.g keyed only on a coarse hash that missed a transitive dependency update), CI can keep restoring a stale cached dependency
             tree that happens to still build and pass tests- while the actual fresh-install build would have failed , masking a real breakage 
             until someone does a cach-free build, often in Prod.

         Q34- How would you implement a merge queue for a high-traffic monorepo so PRs don't get merged against a stale main that later fails
             CI due to another PRs changes?

             GitHub's native merge queue re-tests each PR against the latest main (including other queued PRs ahead of it) before actually merging,
             serializing merges so main never receives a change that wasn't validated against its true, current state- solving the classic 
             problem where two independently-passing PRs break the build only when combined.

         Q35- A workflow needs to run only when a PR is opened against main and modifies files under 'infra/', but should still run on manual 
             dispatch regardless of changed files. How do you configure both triggers correctly?

             Define 2 separate 'on' triggers: '
                                pull_request' with 
                                'branches:[main]' and 

                                'paths: ["infra/**']' for the automatic case

             plus "workflow_dispatch' with no path filter for manual runs, since path filters only apply to the trigger type they're attached to, 
             workflow_dispatch always runs regardless of what changed

         Q36- How would you prevent a compromised GitHub Actions runner from being able to push a tag that triggers a production release workflow, 
             if tag-push is your trigger?

             Restrict who/what can create tags matching your release pattern via a ruleset or protected tag pattern requiring specific permissions, 
             and separately ensure the workflow itself validate the tag was created from an expected, protected branch commit rather than blindly
             trusting any pushed tag matching the pattern, since if runners have broken permissions ,a compromised one could otherwise mint an 
             arbitrary release tag.
       ===============================================================================================

                            SECURITY AND COMPLIANCE

         Q37- Your company needs SOC 2 compliance requiring all prod deployments to be traceable to an approved reviewed commit. How would you
             enforce this at the GitHub/Git level, not just as a policy document?

             Enforce required PR reviews and require status checks via branch protection so no commit reaches the deployment branch without
             approval and passing CI, disable direct pushes entirely (including for admins, if the compliance bar demands it) , and ensure the
             deployment pipeline only ever deploys from that protected branch/tag with deployment logs recording the exact commit SHA deployed, 
             giving a verifiable , non-bypassable audit trial.

         Q38- Explain the actual difference in trust guarantees between a GPG-signed commit and GitHub's 'Verified' badge. Can the badge be 
             misleading?

             A GPG signature cryptographically proves the commit was created by whoever holds the corresponding private key, verifiable independent
             of GitHub. The 'verified' badge is GitHub's own indicator that it successfully checked the signature against a key associated with 
             that account, but it can be misleading if the key itself was compromised, or in some historical edge cased involving unverified email
             associations, so it's an indicator of successful verifiaction, not an absolute guarantee of authorial intent.

         Q39- How would you detect if a malicious insider rewrote history to remove evidence of a specific change, on a repo where force-push 
            is technically still allowed for admins?

            This is exactly why production/audit-critical branch should disable force-push entirely, including for admins, via branch protection, 
            but if that wasn't in place, detection relies on external evidence outside the rewritable Git history itself: CI/CD deployment logs 
            recording commit SHAs at deploy time, GitHub's audit log tracking force-push events, or independent backups/mirrors of the repository
            taken before the rewrite

        Q40- What's your approach to auditing who had write access to a repo at the exact time a specific security incident occurred, months
           after the fact?

           GitHub's organization audit log records permission changes (team/collaborator additions and removals) with timestamps, so you'd 
           reconstruct the access list at the incident time by replaying those events rather than relying on current-state permissions, which
           reflect today, not the past. For orgs on GitHub Enterprise, audit log streaming to an external SEIM extends retention beyond GitHub's 
           own default window, which matters for investigations months later.

       Q41- How do signed commits and signed tags actually protect a software supply chain differently from just having a private repo?

           A private repo only controls whocan view/access the source. It says nothing about whether a specific commit or release artifact 
           genuinely came from an authorized contributor versus someone with compromised write access. Sined commits/tags provide cryptographic 
           proof of authorship independent of repo access controls, which matters specifically for verifying release integrity even in scenarios 
           where access controls might have been bypassed or where the artifact is later distributed outside the repo's access boundary.

       Q42- A GitHub Enterprise org wants to prevent any repository from ever being made public accidentally. How would you enforce this at 
           the platform level rather than trusting individual repo setting?

           GitHub Enterprise cloud/server offers org-level policies restricting repo visibility changes. You can disable the abilitity for members
           to change a repo's visibility at all, or restrict repo creation to internal/private only, removing the accidental-public-flip risk 
           entirely rather than relying on individual admins remembering not to do it.

       Q43- How would you detect and prevent a dependency confusion attack targeting your organization's private package names, from a Git/CI 
           perspective?

           Ensure your package manager configuration explicitly scopes private package names to your internal registry (rather than falling 
           back to the public registry if not found), and add a CI check that fails if any resolved dependency's source doesn't match the expected 
           internal registry for packages under your organization's namespace, since dependency confusion relies on the public registry silently 
           winning when there's ambiguity.

       Q44- Your company is being acquired and needs to demonstrate clean IP provenance for its codebase. What Git-level evidence would actually 
           support that claim?

            Full, unaltered commit history showing authorship tied to employees (not external, unlicensed contributions), consistent authorial 
            email domains matching employment records, and the absence of any large-scale unexplained history rewrites. Auditors would specifically 
            look for gaps or force-pushed history rewrites that could indicate an attempt to odscure the true origin of code, which is part of why
            disabling destructive force-pushes on main is also a due-diligence-friendly practice.
================================================================================================================

                         PERFORMANCE AND ARCHITECTURE JUDGEMENT
            
       Q45- A team's 'git status' takes 10+ seconds on a large repo. What are the most likely causes, and how would you actually diagnose which 
           one it is instead of guessing? (6-8 yrs)

           Common causes are a very large number of tracked files (status has to stat every one), a slow or network-mounte4d filesystem, or 
           antivirus/indexing software intercepting filesystem calls. Diagnose with 'GIT_TRACE_PERFORMANCE=1 git status' to see where time is actually
           spent, and comapre against same repo on local SSD versus the suspect environment to isolate filsystem/hardware cause from repo-structure causes.

       Q46- What's your view on rebase-by-default versus merge-by-default as an org-wide policy, and what team characteristics would push you 
           towards each? (5-7 yrs)

           Rebase-by-default suits smaller, discipline teams prioritizing a clean, linear, easily-bisectable history and comfortable with the 
           coordination cost of force-pushes. Merge-by-default suits larger or more distributed teams where safety (no history rewriting, no coordination
           needed around force-push) matters more than log cleanliness. there's no universally correct answer, its a genuine trade-off tied to team size 
           discipline
           
       Q47- A junior engineer asks why the team doesn't just delete old branches to 'clean up' the repo. What do you tell them about the actual
           cost/benefit here? (7-9 yrs)

           Deleting a merged branch's ref is safe and low-risk since its commits remain reachable through main's history. This is reasonable, routine
           cleanup. But deleting unmerged or historically significant branches (like old release branches still referenced for support) risks losing
           traceability to work that might be needed later, so the real distinction to teach is 'merged and no longer referenced ' versus 'anything
           just because it's old'
           
       Q48- Explain a case where enforcing 'always rebase, never merge' as a blanket team policy actively caused a production incident? (7-9 yrs)

           A realistic case: an engineer rebase a long-running feature branch that several teammates had already branched off of, force-pushing the 
           rewritten history,a teammate's subsequent merge of their own branch -built on the now-invalid old commits silently reintroduces already-fixed 
           bugs because Git treats the old and new versions of the same logical commits as unrelated changes, and this duplicated, unreviewed reintroduction
           ships to production undetected.
           
       Q49- What's the real difference in code review quality between reviewing a single squashed commit versus reviewing a PR's full, unsquashed 
           commit sequence? (4-6 yrs) Backend

            A well-organized unsquashed sequence lets a reviewer follow the author's actual reasoning step by step and review each logical change in 
            isolation, often catching issues a single giant diff would bury. A single squashed view is easier to review quickly for small PR's but for 
            large ones can overwhelm the reviewer with an undifferentiated wall of changes, making it easier for a issue to slip through unnoticed
            
       Q50- How would you decide between Git submodules and a package-manager-based dependency (like npm or Maven package) for sharing internal code 
           between two repos? Senior Devops Engineer (6-8 yrs) 

           Submodules make sense when sonsumers need to work with the shared code's exact source at a specific commit, potentially modifying it in 
           lockstep (like a tightly coupled internal library still under active co-development) . A published package is preferable once the shared 
           code has a stable , versioned interface . It decouples consumer and provider release cycles and avoids submodules well-known workflow 
           friction for most day-to-day usage
           
       Q51- A CI pipeline's build time scales linearly with repository history depth even though it only needs the current code. What's the fix, and 
          what would you check first? Staff Engineer (8-10 yrs)

          Check whether CI is doing a full clone by default instead of a shallow clone ==>> 'git clone --depth 1' 
                                                                         fetches only the latest commit's tree, which should make build time 
          independent of history length. If it's already shallow and still scalling with history somehow, the actual bottleneck is likely elswhere 
          (large file checkout time, dependency installation) and history depth is a red herring worth ruling out with 'GIT_TRACE_PERFORMANCE'

       Q52- How would you architect Git repository ownership and CI resource allocation for an org where one team's repo regularly consumes 
          disproportionate shared CI runner capacity?  Engineering Manager (8 + yrs)

          Introduce per-term or per-repo CI concurrency limits and dedicted runner pools so one team's build volume can't starve, and separetlely 
          investigate whether that team's excessive usage stems from an inefficient pipeline (redundant full rebuilds, missing caching) that's worth 
          fixing at the source rather than just provisioning more shared capacity around the symptom.
         
       Q53- What's your framework for deciding whether a slow, painful Git workflow problem should be fixed by changing team process, or by investing 
          in better tooling? site reliabi;ity Engineer lead (5-7 yrs)

          If the pain stems from a small number of engineers not following an achievable , well-understood best practice (like committing generated
          files),process/education fixes it cheaply. If the pain is structural the workflow that would 'fix' it requires discipline that doesn't 
          scale with team size, or the tooling itself lacks a feature the teams fundamentally needs ( like fine-grained path-based CI at monorepo scale)
          That's a signal to invest in tolling rather than repeatedly re-training people against friction the tools should be removing.

       Q53-  A newly onboarded senior engineer proposes replacing your team's Git hosting with a self-hosted solution purely for control, despite
          GitHub Enterprise already meeting your compliance needs. How do you evaluate this proposal? Platform Engineering lead (7-9 yrs)

           weigh the concrete, named gap self-hosting would actually close. If GitHub Enterprise already satisfies compliance, uptime, and audit requirements, 
           'more control' alone isn't a sufficient justification against the real operational cost of running and securing your own Git infrastructure, 
           including patching, backups, and availability that a managed platform already handles. This is a case for pushing back and asking the proposer
           to articulate a specific unmet requirement, not a default 'no' , since there are legitimate reasons (data residency, extreme compliance regimes) 
           where self-hosting is genuinely correct.
       
       Q54- Two of your senior engineers strongly disagree on rebase-vs-merge policy and it's stalling team decision. As the tech Lead, how do you
           actually resolve this? Principal Engineer (10+ yrs) 

           Reframe the debate around the team's actual constrainst history readability needs, force-push coordination overhead, team size and distribution
           rather personal preference, since both approaches are legitimate depending on context. Make a time-boxed decsion, document the reasoning so it
           isn't relitigated every sprint, and treat it as reversible: commit to revisiting it after a set period if it's genuinely causing measurable pain,
           rather than letting the disagreement block the team indefinitely.
       
       










             











