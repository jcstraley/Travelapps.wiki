
# Comprehensive Test Plan for "Pointer" and "Pointer Cleanup" Milestone

### Overview

**Product:** Cato - Wireless Gesture Controller  
**Project:** Pointer Cleanup Milestone  
**Testing Duration:** 40 hours (total for both testers)  
**Team Size:** 2 testers  
**Total Tests:** Each feature tested at least 3 times  
**Documentation Tool:** MyCato Web App (Chrome browser required)  

### Objectives

1. Verify the implementation and functionality of the Pointer Cleanup features.
2. Ensure all features meet the required specifications.
3. Identify any bugs or issues and report them for resolution.
4. Assess the usability and accessibility for persons with upper limb motor impairments.
5. Prepare for deployment in school environments with occupational therapists.

### Assumptions

1. **DFU (Device Firmware Update):**
   - DFU refers to updating the device firmware over interfaces like Bluetooth or serial connections.

2. **Watchdog Timer:**
   - The watchdog timer resets the device if it becomes unresponsive or enters an erroneous state, ensuring the device remains operational.

3. **IMU (Inertial Measurement Unit):**
   - The IMU measures the device's motion and orientation using accelerometers and gyroscopes. Testing involves verifying accurate detection and reporting of motion and orientation changes.

4. **Self-calibration for Drift Correction:**
   - Self-calibration involves the device automatically adjusting its sensors to correct any drift in readings, maintaining accuracy.

5. **Pointer Routine:**
   - The pointer routine involves the functionality related to the movement and control of the pointer on a screen. Testing focuses on the accuracy, responsiveness, and reliability of pointer movements.

6. **Idle Conditions and Active Conditions:**
   - Idle conditions refer to the device being inactive, while active conditions refer to it being in use. Testing ensures the device correctly identifies and transitions between these states.

7. **Bluetooth NoConn Indicator:**
   - This indicator signals when the device is not connected to a Bluetooth host, likely through an LED or visual software indicator.

8. **Dynamic Mouse Settings:**
   - These settings allow users to adjust the sensitivity and speed of the mouse pointer based on head movement speed, enhancing precision and usability.

9. **Peer Selection - Remove Double-Tap to Confirm (Timeout instead):**
   - Peer selection involves connecting or pairing with another device. Removing the double-tap confirmation in favor of a timeout means selection is automatically confirmed after a set period.

10. **Port to XIAO:**
    - This refers to adapting the device's firmware or software to run on the XIAO microcontroller, which may have different capabilities or constraints.

11. **File System Monitoring from Async Modules:**
    - This involves tracking file system changes or states using asynchronous modules, which operate independently of the main process.

### Entry Criteria

1. **Hardware and Software:** All necessary hardware (Cato devices) and software (MyCato Web App, Chrome browser) are available and operational.
2. **Documentation:** Test cases, test scripts, and user guides are ready and accessible.
3. **Configuration:** All Cato devices are configured and paired with the testing environment.
4. **Test Environment:** The testing environment is stable and configured according to the requirements.

### Exit Criteria

1. **Test Completion:** All test cases have been executed, and the results are documented.
2. **Defect Resolution:** All critical and major defects are resolved or deferred with a mitigation plan.
3. **Test Report:** A comprehensive test report is generated and reviewed.
4. **Sign-off:** The project stakeholders have reviewed and approved the test results.
5. **User Feedback:** Feedback from testers regarding usability and accessibility is collected and analyzed.

### Test Plan Structure

#### 1. **Setup (4 hours total)**

- Device Registration and Configuration (2 hours)
  - **Issue:** None specific, general setup.
- Calibration and Pairing (2 hours)
  - **Issue:** None specific, general setup.
- Documentation setup (incorporated into each test session)

#### 2. **Feature Testing (28 hours total, divided equally between testers)**

The tests are grouped into categories based on functionality and natural user interaction. Each category represents a typical user activity or interaction scenario. Blocked test cases are noted.

#### **A. Device Initialization and Configuration (5 hours)**

##### **Device Registration and Naming**
**Steps:**
1. Power on the Cato device.
2. Open the MyCato Web App in Chrome browser.
3. Connect the Cato device via USB.
4. Register the device by clicking "+" under "Devices".
5. Name the device and save.
6. Verify the device appears under registered devices.
   - **Issue:** None specific, general setup.

##### **Orientation and Connection Setup**
**Steps:**
1. Open MyCato Web App.
2. Navigate to the device settings.
3. Set the orientation for the device (glasses, hat brim, etc.).
4. Save the configuration.
5. Verify the orientation setting is saved correctly.
   - **Issue:** None specific, general setup.

##### **Bluetooth Connectivity**
**Steps:**
1. Power on the Cato device.
2. Open the Bluetooth settings on the host device.
3. Search for available Bluetooth devices.
4. Select the Cato device from the list.
5. Confirm the connection in MyCato.
6. Check the Bluetooth device name, appearance, and battery level reporting.
   - **Issues Covered:**
     - Bluetooth Device Name #65
     - Bluetooth NoConn Indicator #70
     - Bluetooth - Advertising Name #45
     - Bluetooth - Appearance #27
     - Bluetooth - Battery Level #44

#### **B. Pointer and Gesture Configuration (6 hours)**

##### **Pointer Routine**
**Steps:**
1. Open MyCato Web App and navigate to the pointer settings.
2. Move the Cato device and observe the pointer movement on the screen.
3. Adjust the pointer sensitivity settings.
4. Test pointer accuracy by moving the cursor to specific targets.
5. Verify the pointer responds accurately to movements.
   - **Issue:** Pointer Routine #9

##### **Gesture Mapping**
**Steps:**
1. Open MyCato Web App and navigate to the gesture settings.
2. Configure gestures for actions (e.g., nods, tilts).
3. Save the gesture settings.
4. Perform the configured gestures and observe the corresponding actions.
5. Verify gestures are recognized and actions are executed correctly.
   - **Issue:** Gesture Mapping #48

##### **Dynamic Mouse Settings**
**Steps:**
1. Open MyCato Web App and navigate to the dynamic mouse settings.
2. Adjust the slow and fast movement parameters.
3. Save the settings.
4. Move the Cato device at different speeds.
5. Verify the pointer speed changes according to the settings.
   - **Issue:** Dynamic Mouse Settings #47

#### **C. Power Management and Indicators (5 hours)**

##### **Battery Level Monitoring**
**Steps:**
1. Open MyCato Web App and navigate to the battery settings.
2. Check the current battery level of the Cato device.
3. Use the device until the battery level changes.
4. Verify the battery level reporting is accurate.
   - **Issue:** Battery Level #44

##### **Sleep and Wakeup**
**Steps:**
1. Open MyCato Web App and navigate to the power management settings.
2. Configure the sleep timeout settings.
3. Allow the device to enter sleep mode by being idle.
4. Perform wakeup gestures (e.g., tilt left, significant motion).
5. Verify the device enters and exits sleep mode correctly.
   - **Issues Covered:**
     - Sleep and Indicators #55
     - Wakeup (Tap) #58 (Blocked)
     - Wakeup (Significant Motion) #59 (Blocked)
   - **Status:** Blocked

##### **Indicator Light**
**Steps:**
1. Observe the indicator light status on the Cato device.
2. Perform actions that should change the indicator light status.
3. Verify the indicator light reflects the correct status for each action.
   - **Issue:** Indicator Light #28

#### **D. Device Functionality Validation (7 hours)**

##### **IMU Functionality**
**Steps:**
1. Open MyCato Web App and navigate to the IMU settings.
2. Perform calibration of the IMU.
3. Move the Cato device in various orientations.
4. Verify the IMU accurately detects and reports the orientation.
   - **Issues Covered:**
     - IMU - Working #48
     - IMU - Orientation #32
   - **Status:** Blocked

##### **Self-calibration for Drift Correction**
**Steps:**
1. Open MyCato Web App and navigate to the drift correction settings.
2. Initiate the self-calibration process.
3. Observe the device for any drift.
4. Verify the device corrects drift automatically.
   - **Issue:** Self-calibration for Drift Correction #38

##### **Watchdog Timer**
**Steps:**
1. Simulate a condition where the device becomes unresponsive.
2. Observe if the watchdog timer resets the device.
3. Verify the device resets and returns to normal operation.
   - **Issue:** Watchdog #17

#### **E. Advanced Features and System Validation (5 hours)**

##### **DFU - Device Firmware Update**
**Steps:**
1. Open MyCato Web App and navigate to the firmware update section.
2. Select the option for serial or Bluetooth update.
3. Upload the new firmware file.
4. Initiate the firmware update process.
5. Verify the firmware updates successfully.
   - **Issues Covered:**
     - DFU -- Code-Only Serial Update #62
     - DFU -- Bluetooth Update #63
   - **Status:** Blocked

##### **File System Monitoring**
**Steps:**
1. Open MyCato Web App and navigate to the file system settings.
2. Enable monitoring for file system changes.
3. Perform actions that modify the file system.
4. Verify the changes are accurately reported.
   - **Issue:** Monitor File System from Async Modules #67
   - **Status:** Blocked

##### **Memory Monitoring**
**Steps:**
1. Open MyCato Web App and navigate to the memory monitoring settings.
2. Enable memory monitoring.
3. Perform various actions using the Cato device.
4. Verify memory usage is tracked and reported accurately.
   - **Issue:** Memory Monitoring #31

#### **F. User Interaction Scenarios (6 hours)**

##### **Single Pointer Mode**
**Steps:**
1. Set the Cato device to single pointer mode.
2. Use the pointer to navigate and interact with a Windows, macOS, or iPadOS device.
3. Perform various tasks such as clicking, dragging, and selecting.
4. Verify the pointer performs all interactions correctly.
   - **Issue:** Pointer Routine #9

##### **Dual-Cato Pointer-Clicker Setup**
**Steps:**
1. Set up two Cato devices: one for pointer and one for clicker.
2. Use the pointer to navigate and the clicker to perform clicks.
3. Perform tasks requiring both pointer and clicker.
4. Verify the pointer and clicker work seamlessly.
   - **Issue:** Pointer Routine #9

##### **Gesture Mouse Mode**
**Steps:**
1. Set the Cato device to gesture mouse mode.
2. Configure gestures for mouse actions in MyCato.
3. Perform the configured gestures.
4. Verify the gestures perform the corresponding mouse actions accurately.
   - **Issue:** Gesture Mapping #48

##### **Convert Erase Timeout Cancel to Confirm**
**Steps:**
1. Open MyCato Web App and navigate to the device settings.
2. Perform actions that trigger an erase timeout.
3. Verify that the device now cancels instead of confirming.
   - **Issue:** Convert Erase Timeout Cancel to Confirm #57

##### **Peer Selection - Remove Double-Tap to Confirm (Timeout instead)**
**Steps:**
1. Open MyCato Web App and navigate to the peer selection settings.
2. Select a peer device.
3. Verify that the peer selection is confirmed via timeout instead of double-tap.
   - **Issue:** Peer Selection - Remove Double-Tap to Confirm (Timeout instead) #60

##### **Validate Compatibility with MyCato**
**Steps:**
1. Open MyCato Web App.
2. Pair the device with MyCato.
3. Perform various actions to ensure full compatibility.
4. Verify all MyCato functionalities work as expected.
   - **Issue:** Validate Compatibility with MyCato #68

##### **Correct Upload Script (Load_Zephyr.sh)**
**Steps:**
1. Open the terminal and navigate to the script location.
2. Run `./Load_Zephyr.sh`.
3. Verify that the script uploads the firmware correctly.
   - **Issue:** Correct Upload Script (Load_Zephyr.sh) #69

##### **Event Consolidation / Optimization**
**Steps:**
1. Open MyCato Web App.
2. Navigate to the event management section.
3. Perform various events to test consolidation and optimization.
4. Verify events are managed efficiently.
   - **Issue:** Event Consolidation / Optimization #74

##### **Reset via Button 1 (IRQ)**
**Steps:**
1. Press and hold Button 1 on the Cato device.
2. Observe the device reset.
3. Verify the device resets and operates correctly.
   - **Issue:** Reset via Button 1 (IRQ) #73

##### **Boot Behavior on Incorrect Config**
**Steps:**
1. Configure the device with incorrect settings.
2. Power cycle the device.
3. Observe the boot behavior.
4. Verify the device handles incorrect configurations properly.
   - **Issue:** Boot Behavior on Incorrect Config #64

##### **Enhance IMU Capabilities**
**Steps:**
1. Open MyCato Web App and navigate to the IMU settings.
2. Perform advanced motion tests.
3. Verify the IMU capabilities are enhanced.
   - **Issue:** Enhance IMU Capabilities #72

### Documentation and Reporting (3 hours total)

**Steps:**
1. Record test results and observations in MyCato Web App.
2. Generate a detailed test report summarizing the outcomes.
3. Review and analyze the test results.
4. Prepare defect logs and resolution plans for any issues found.

### Next Steps: Deployment in School Environments

**Steps:**
1. Conduct pilot tests with persons with upper limb motor impairments and their occupational therapists.
2. Provide training sessions for occupational therapists and caregivers.
3. Develop comprehensive user guides and instructional videos.
4. Establish a feedback loop to gather insights from users and therapists.
5. Analyze feedback and make necessary adjustments to the device and software.
6. Plan for regular updates and improvements based on user feedback.

### Presenting Test Outcomes to OTs

**Steps:**
1. Prepare a test summary report including an executive summary, feature validation, user feedback, accessibility findings, and recommendations.
2. Create a presentation explaining the purpose of the Cato device, the test process, key findings, and next steps.
3. Present the findings to occupational therapists, highlighting the benefits and usability for clients with upper limb motor impairments.

---

##Appendix

### Issues Covered in the Test Plan

1. **Pointer Routine #9**
2. **Idle Conditions #30**
3. **Active Conditions #29**
4. **Indicator Light #28**
5. **Sleep #53**
6. **Battery Level #44**
7. **IMU - Working? #48**
8. **Bluetooth - Connectable #46**
9. **Bluetooth - Advertising Name #45**
10. **Bluetooth - Appearance #27**
11. **Bluetooth - Battery Level #44**
12. **Self-calibration for Drift Correction #38**
13. **Validate Computer vs Self-writable Boot Conditions for Zephyr #34**
14. **HW_UID #33**
15. **IMU - Orientation #32**
16. **Watchdog #17**
17. **Port to XIAO #54**
18. **Convert Erase Timeout Cancel to Confirm #57**
19. **Peer Selection - Remove Double-Tap to Confirm (Timeout instead) #60**
20. **Bluetooth Device Name #65**
21. **Validate Compatibility with MyCato #68**
22. **Correct Upload Script (Load_Zephyr.sh) #69**
23. **Bluetooth NoConn Indicator #70**
24. **Sleep and Indicators #55**
25. **DFU -- Code-Only Serial Update #62**
26. **Event Consolidation / Optimization #74**
27. **Memory Monitoring #31**
28. **DFU -- Bluetooth Update #63**
29. **Reset via Button 1 (IRQ) #73**
30. **USB Device Name #8**
31. **Wakeup (Tap) #58**
32. **Wakeup (Significant Motion) #59**
33. **FileSystem -- Keep Open During Sleep #61**
34. **Boot Behavior on Incorrect Config #64**
35. **Monitor File System from Async Modules #67**
36. **Bluetooth NoConn Fix #71**
37. **Enhance IMU Capabilities #72**

### Test Cases Addressing Each Issue

1. **Pointer Routine**
   - **Issue:** Pointer Routine #9

2. **Idle Conditions**
   - **Issue:** Idle Conditions #30

3. **Active Conditions**
   - **Issue:** Active Conditions #29

4. **Indicator Light**
   - **Issue:** Indicator Light #28

5. **Sleep and Wakeup**
   - **Issues Covered:** 
     - Sleep #53
     - Sleep and Indicators #55
     - Wakeup (Tap) #58 (Blocked)
     - Wakeup (Significant Motion) #59 (Blocked)

6. **Battery Level Monitoring**
   - **Issue:** Battery Level #44

7. **IMU Functionality**
   - **Issues Covered:** 
     - IMU - Working? #48
     - IMU - Orientation #32 (Blocked)
     - Enhance IMU Capabilities #72

8. **Bluetooth Connectivity**
   - **Issues Covered:** 
     - Bluetooth - Connectable #46
     - Bluetooth - Advertising Name #45
     - Bluetooth - Appearance #27
     - Bluetooth - Battery Level #44
     - Bluetooth Device Name #65
     - Bluetooth NoConn Indicator #70
     - Bluetooth NoConn Fix #71

9. **Self-calibration for Drift Correction**
   - **Issue:** Self-calibration for Drift Correction #38

10. **Watchdog Timer**
    - **Issue:** Watchdog #17

11. **DFU - Device Firmware Update**
    - **Issues Covered:** 
      - DFU -- Code-Only Serial Update #62
      - DFU -- Bluetooth Update #63 (Blocked)

12. **File System Monitoring**
    - **Issue:** Monitor File System from Async Modules #67 (Blocked)

13. **Memory Monitoring**
    - **Issue:** Memory Monitoring #31

14. **Gesture Mapping**
    - **Issue:** Gesture Mapping #48

15. **Dynamic Mouse Settings**
    - **Issue:** Dynamic Mouse Settings #47

16. **Convert Erase Timeout Cancel to Confirm**
    - **Issue:** Convert Erase Timeout Cancel to Confirm #57

17. **Peer Selection - Remove Double-Tap to Confirm (Timeout instead)**
    - **Issue:** Peer Selection - Remove Double-Tap to Confirm (Timeout instead) #60

18. **Validate Compatibility with MyCato**
    - **Issue:** Validate Compatibility with MyCato #68

19. **Correct Upload Script (Load_Zephyr.sh)**
    - **Issue:** Correct Upload Script (Load_Zephyr.sh) #69

20. **Event Consolidation / Optimization**
    - **Issue:** Event Consolidation / Optimization #74

21. **Reset via Button 1 (IRQ)**
    - **Issue:** Reset via Button 1 (IRQ) #73

22. **USB Device Name**
    - **Issue:** USB Device Name #8

23. **Boot Behavior on Incorrect Config**
    - **Issue:** Boot Behavior on Incorrect Config #64

24. **FileSystem -- Keep Open During Sleep**
    - **Issue:** FileSystem -- Keep Open During Sleep #61 (Blocked)

25. **Validate Computer vs Self-writable Boot Conditions for Zephyr**
    - **Issue:** Validate Computer vs Self-writable Boot Conditions for Zephyr #34

26. **HW_UID**
    - **Issue:** HW_UID #33

27. **Port to XIAO**
    - **Issue:** Port to XIAO #54

