Sure, Jay Cee! Here's the complete document combining the detailed test steps and the comprehensive test plan:

---

# Comprehensive Test Plan for "Pointer Cleanup" Milestone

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
   - **Issue:** Battery Level #50

##### **Sleep and Wakeup**
**Steps:**
1. Open MyCato Web App and navigate to the power management settings.
2. Configure the sleep timeout settings.
3. Allow the device to enter sleep mode by being idle.
4. Perform wakeup gestures (e.g., tilt left, significant motion).
5. Verify the device enters and exits sleep mode correctly.
   - **Issues Covered:**
     - Sleep and Indicators #55
     - Wakeup (Tap) #58
     - Wakeup (Significant Motion) #59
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
   - **Issue:** IMU - Working #48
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

