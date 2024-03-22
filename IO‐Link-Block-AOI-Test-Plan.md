## Test Plan Usage
1. Open Test Report Template and copy the following test plan into the checklist, change list to checkbox bullets.
1. Print out the document and hard copy fill it out.
1. Once complete scan and upload results to AOI folder in github. Name it with the AOI, rev, and test date.

## Test Plan
1.	Import L5K into Studio, create catalog ACD, verify all IO-Link Blocks are present in project.
2.	Create Blank ACD Project for your Test PLC of choice.
3.	Drag over IO-Link Block Device and corresponding Block AOI from Catalog to Project
4.	Verify AOI Version matches Rev file and Revision Notes from txt file in github.
5.	Verify AOI Description matches txt file in github.
6.	Configure IP Address of local block.
7.	Bring copy of 8IOL AOI into Logic
8.	Create tag instances of AOI, Common Data, Read MSG, and Write MSG
9.	Tie TBEN I, O, and C Data to AOI
10.	Setup SEND MSG instructions with correct PATH, Service Code 4b, Class 67, Send and Receive Arrays to Common Data Send/Receive Arrays
11.	Setup Write MSG instructions the same but change service code to 4C
12.	Download Program to PLC
13.	Check all DXPs with Input signal
14.	Check DXPs with output signal
15.	Plug IO-Link device into each port in turn and verify the right IOLDevice Output turns on and correct VID/DID shows up in the Common Data. Checking the VID/DID verifies the Read MSG was setup and working correctly.
16.	Trigger each IO-Link Port to DI setting and make sure the correct port goes to DI.
17.	Test IOL port in DI mode with inputs
18.	Trigger each DXP Disable Setting and make sure the correct port is disabled.
19.	Import Universal Device Info and point it at a port that has a device.
20.	Write the App Tag to the device. This tests the Write MSG is working correctly.
21.	Import Generic Device AOI and point it to each Port in turn, read an input and write an output. This will verify the Port Process data mapping.

