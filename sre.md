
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
               100% of everything and the DR pilot light has a small portion of the app
