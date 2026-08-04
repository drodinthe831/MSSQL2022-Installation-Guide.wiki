# Standard VM Configuration

The configuration recommendations are general guidelines to deploy an on-premise SQL Server High Availablility cluster.

## VM Base Configuration
A moderate database load configuration setup allow for NUMA (Non-Uniform Memory Access).
1. CPU (Central Processing Unit)
   1. Two VM Sockets Minimum
   1. Eight VM Cores Per Socket

## Disk Drives
The VMWare ParaVirtualize SCSI (PVSCSI) Controller drivers to obtain the optimal I/O rate and provides higher queue depth if required. 
1. Thick provision all the VMDKs (Virtual Hard Disk)
   1. Place data, transaction logs and backup files into separate VMDKs and possibly on separate datastore. 
1. Create disk drives and drive letter to the following:
   1. C:\ drive labeled SYS (100GB)
   1. D:\ drive labeled DATA (500GB w/64bit sectors)
   1. L:\ drive labeled LOGS (100GB w/64bit sectors)
   1. T:\ drive labeled TEMP (100GB w/64bit sectors)
