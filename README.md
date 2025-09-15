# Writing a eBPF program to block all the traffic to port 4040
### Idea
- Ill use cgroups to connect the hooks to kernel where using the socket filtering I could block all the traffic that is assigned to the process
"myprocesss" and going to port 4040. 
- This will block or drop the traffic
