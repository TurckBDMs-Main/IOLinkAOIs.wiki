## Test Plan Usage
1. Open Test Report Template and copy the following test plan into the checklist, change list to checkbox bullets.
1. Print out the document and hard copy fill it out.
1. Once complete scan and upload results to AOI folder in github. Name it with the AOI, rev, and test date.

## Test Plan
1. Import L5K into Studio, create catalog ACD, verify all IO-Link Blocks are present in project.
1. Create Blank ACD Project for your Test PLC of choice.
1. Drag over IO-Link Block Device and corresponding Block AOI from Catalog to Project
1. Verify AOI Version matches Rev file and Revision Notes from txt file in github.
1. Verify AOI Description matches txt file in github.
1. Configure IP Address of local block.
1. Bring copy of 8IOL AOI into Logic
1. Create tag instances of AOI, Common Data, Read MSG, and Write MSG
1. Tie TBEN I, O, and C Data to AOI
1. Setup SEND MSG instructions with correct PATH, Service Code 4b, Class 67, Send and Receive Arrays to Common Data Send/Receive Arrays
1. Setup Write MSG instructions the same but change Class to 68
1. Download Program to PLC
1. Check all DIs with signal (Note: All IO-Link Pins will not show LED but will show change of signal state, this is because IO-Link is still active just not throwing a diagnostic error)
1. Check DXPs with output signal
1. Plug IO-Link device into each port in turn and verify the right IOLDevice Output turns on and correct VID/DID shows up in the Common Data. Checking the VID/DID verifies the Read MSG was setup and working correctly.
1. Trigger each IO-Link Port to DI setting and make sure the correct port is goes to DI.
1. Trigger each DXP Disable Setting and make sure the correct port is disabled.
1. Import Universal Device Info and point it at a port that has a device.
1. Write the App Tag to the device. This tests the Write MSG is working correctly.
1. Import Generic Device AOI and point it to each Port in turn, read an input and write an output. This will verify the Port Process data mapping.
