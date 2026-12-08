
    SLI: What we Measure(Actual uptime 99.99%)

    SLO: What we target (internal goal 99.99%) 

    SLA: What we promise (commitment to customers 99.99%)

    Cloud eng==>> provision the infra

    devOps eng==>> deploy the apps

    SRE ==>> proactively monitor apps and infra / reliability

    MMTR (Mean Time To Recover) Average time taken to restore the application after a failure  ==>> How fast we recover

    MTTF (mean Time To Failure)  Average time the application runs successfully before a failure occurs. How long it runs before failure
    ====================================================================================================================================
                           Disaster Recovery Terms
                           
    RTO : Recovery Time Objective (how quickly we must get the application back)

    RPO : Recovery Point Objective (How much data we can afford to lose) How much data is ok to lose 

                          WHY IS VM MIGRATION IMPORTANT?

        1- Disaster recovery: 
                    Recover workloads if a region becomes unavailable
        2- Low Latency:
                    Bring applications closer to users
        3- High Availability:
                    Avoid dependence on one geographical region
        4- Compliance
                    Store data in legally permitted locations
        5- Cost Optimization
                    Move workloads to a more cost-effective region.
                    
    ====================================================================================================================================
                          DISASTER RECOVERY STRATEGIES
        1- we start by taking backup of the resource (EC2) every day. when an app crashes 
               we take the backup from the primary region, then we store it in either s3 or vault
               we go to AWS backups where we stored the backup==>> vaults (our default storage location) ==>> default==>> Restore backup
               For backup and restore DR strategy we don't have 2 regions but only one.
        2- Pilot light
               Here we have 2 regions. we don't take the complete prod backup but only the important components. The primary region has 
               100% of everything and the DR pilot light has a small portion of the app. The secondary region actually has only a snap 
               shot of the infra

               Keep essential infrastructure running at a minimal level and activate the remaining resources when needed.

        3- Warm Standby: Here for example if we have EKS cluster with 13 nodes. 10 will be in primary region, and 3 in secondary region
           also known as the warm standby region. During a disaster nodes will be scaled , and we promote the database then traffic is
           sent to the seconadry region 

           Advantage: Fast recovery, and Lower complexity than Active-Active

           Disadvantage: Higher Cost, DR infrastructure region (warm standby)  Must stay running

        4- Active -Active (Multi-region) here we have 2 regions running with same information( EKS and database). All actively 
            serving traffic.
             Advantage: very fast recovery, minimal downtime, and high availability
             Disadvantage: Highest cost, highest complexity, Data consistency challenges and more operational complexity

        ===========================================================================================================================

                        ERROR BUDGET IN SRE 

        It the allowed amount of downtime or failures within an SLO. giving teams the flexibility to make changes
            (like a new feature) safely


        for example an Amazon E-commerce App

        SLO =99.99% (uptime target) ==>> they app should be avail 525,600 minutes/year * (1-99.99%) allowed downtime = 52.56 
           minutes per year

           If they used only 20 minutes (~~0.0038%) of downtime  ==>> they still have 32.56 minutes left to roll out new features,
           updates, or experiments safely

        Error budget is how we are using our SLO time for changes and innovation. How we maximize this time












