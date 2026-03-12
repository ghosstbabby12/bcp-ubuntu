# CPU Process Monitoring in AWS EC2

## Project Objective
Monitor system processes and CPU usage in a Linux server running on AWS EC2.

## Environment

Cloud Provider: AWS  
Instance Type: t3.micro  
Operating System: Ubuntu 24.04  

## Tools Used

- ps
- htop
- stress
- mpstat

## Commands Used

List active processes:

ps aux

Monitor processes in real time:

htop

Generate CPU load:

stress --cpu 2 --timeout 60

Monitor CPU per core:

mpstat -P ALL 1

## Results

During the stress test both CPU cores reached close to 100% usage, showing how Linux distributes processes across CPU cores.

## Conclusion

Linux provides powerful tools to analyze system processes and CPU usage, allowing system administrators to monitor and optimize performance.
