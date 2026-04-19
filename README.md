\# Oracle GoldenGate 19c Replication Project



\## Overview

This project demonstrates real-time data replication using Oracle GoldenGate 19c.



\## Environment

\- Oracle 19c Multitenant (CDB + PDB)

\- Windows 10

\- GoldenGate 19c



\## Configuration

\- Integrated Extract (EXT1)

\- Integrated Replicat (REP1)

\- Manager Process (MGR)



\## Files Included

\- configs/ → Parameter files (ext1.prm, rep1.prm, mgr.prm)

\- scripts/ → SQL scripts for table creation and testing

\- setup/ → GoldenGate report files (proof of execution)



\## Steps Performed

1\. Enabled ARCHIVELOG mode

2\. Enabled supplemental logging

3\. Configured Extract and Replicat

4\. Started Manager, Extract, Replicat

5\. Verified real-time data replication



\## Result

Successful replication of data from source to target database with zero lag.

