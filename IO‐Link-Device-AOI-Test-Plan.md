## Test Plan Usage
1. Open Test Report Template and copy the following test plan into the checklist, change list to checkbox bullets, replace process and acyclic test plan bullets with device specific test plans.
1. Print out the document and hard copy fill it out.
1. Once complete scan and upload results to AOI folder in github. Name it with the AOI, rev, and test date.


## Test Plan
1. Drag over IO-Link Device AOI from Catalog to Project
1. Verify AOI Version matches Rev file and Revision Notes from txt file in github.
1. Verify AOI Description matches txt file in github.
1. Create tag instances of AOI
1. Configure port of device
1. Copy Common Data tag
1. Download project to PLC
1. Verify the Wrong or Missing Device is not on
1. Disconnect Device and verify missing device is on
1. Connect incorrect device and verify missing device stays on
1. Reconnect correct device and verify missing devices goes off
1. Add test contact to disable / enable AOI.  Verify acyclic data points recover
1. Verify data points go to zero when Wrong or Missing Device detected
1. Add Test Plan for Process Data of specific device from github txt file.
1. Add Test Plan for Acyclic Data of specific device from github txt file.