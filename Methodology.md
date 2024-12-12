I will configure and install three virtual machines:
_**Just to clarify I will make my documentation of setting up all the virtual machines, so I will not reuse anyone else's configuration documentation. I will also work to create my visuals for this project_

**What I will need:**

- VM ware/virtual box downloaded
- 3 configured virtual machines (I haven't decided which machine will be logging/data collecting, but I will)
- Knowing all the commands to be able to configure and test this attack
- To know what type of SQL injection needs to be deployed on two machines
- Good open-source log/data collector


**Kali:** https://www.ifixit.com/Guide/How+to+Install+Kali+Linux+onto+a+Virtual+Machine/150086?srsltid=AfmBOoo9ZVYkrMhufpRS1uW9UjtSqyVXhHF8IVEIX6wb0tWdbQntzFbm

**Ubuntu:** https://medium.com/@florenceify74/how-to-download-install-and-run-ubuntu-in-vmware-workstation-ce5f2d4d0438

**Windows:** https://learn.microsoft.com/en-us/windows/deployment/windows-deployment-scenarios

Top three open source software for data logging and tracking (through Google search): Graylog, Syslog-ng, Elastic stack

At this moment, I am not sure how I will analyze the data, but if I have two different virtual machines I am testing on, I could see (data-wise) which software for data log picks up faster or if there is a change directly in the virtual machine. I assume all data will end up in an Excel sheet or a Google sheet labeled properly. I will log the attack using two sources on the Windows box. Kali is the attacker, Ubuntu is the web application, we will see the traffic of the attack and what was communicated from it, and Windows is where the database is and will log the data found from the attack using two sources MYSQL application log and and Windows event viewer log.






Extra notes... more to come:
https://docs.google.com/document/d/19_TZaUCGvNfU6gcqeHbgYarVKbfgXKMbrjN5KdVYnO4/edit?usp=sharing


