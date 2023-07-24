Instructions on installing nexus on WSL2 (Ubuntu 22.04)

Note; need to ensure the [file handle limit](https://help.sonatype.com/repomanager3/product-information/sonatype-nexus-repository-system-requirements) is sane or will face corruption issues:  
```ulimit -Hn```  
![image](https://github.com/fistralpro/dev_setup/assets/80547781/60d85b83-0b2f-4857-9e6d-2e8e28da0e62)

Always a tradeoff between cost complexity and speed so I decided to go with the [single node with backup](https://help.sonatype.com/repomanager3/planning-your-implementation/resiliency-and-high-availability) - which is good enough as a single user for now.



https://blog.sonatype.com/sonatype-nexus-installation-using-docker

https://help.sonatype.com/repomanager3/planning-your-implementation/backup-and-restore

https://hub.docker.com/r/sonatype/nexus/