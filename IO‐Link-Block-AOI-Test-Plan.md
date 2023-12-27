1. Import L5K into Studio, create catalog ACD, verify all IO-Link Blocks are present in project.
2. Create Blank ACD Project for your Test PLC of choice.
3. Drag over IO-Link Block Device and Block AOI from Catalog to Project
4. Configure IP Address of local block.
5. Bring copy of 8IOL AOI into Logic
6. Create tag instances of AOI, Common Data, Read MSG, and Write MSG
7. Tie TBEN I, O, and C Data to AOI
8. Setup SEND MSG instructions with correct PATH, Service Code 4b, Class 67, Send and Receive Arrays to Common Data Send/Receive Arrays
9. Setup Write MSG instructions the same but change Class to 68
10. Download Program to PLC
11. Check all DIs with signal (Note: All IO-Link Pins will not show LED but will show change of signal state, this is because IO-Link is still active just not throwing a diagnostic error)
12. Check DXPs with output signal
13. Plug IO-Link device into each port in turn and verify the right IOLDevice Output turns on and correct VID/DID shows up in the Common Data. Checking the VID/DID verifies the Read MSG was setup and working correctly.
14. Trigger each IO-Link Port to DI setting and make sure the correct port is goes to DI.
15. Trigger each DXP Disable Setting and make sure the correct port is disabled.
16. Import Universal Device Info and point it at a port that has a device.
17. Write the App Tag to the device. This tests the Write MSG is working correctly.
18. Import Generic Device AOI and point it to each Port in turn, read an input and write an output. This will verify the Port Process data mapping.
