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
1. Test Process Data Mapping as Necessary
1. Test Acyclic Index Parameters as necessary