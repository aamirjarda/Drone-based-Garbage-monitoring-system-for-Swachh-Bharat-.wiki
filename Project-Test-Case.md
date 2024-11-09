| Sl. No. | Test Case ID | Test Scenario                       | Test Steps                                                                                                 | Prerequisites                   | Test Data                              | Expected/Intended Results                                                                                     | Actual Results                              | Test Status – Pass/Fail |
|---------|--------------|-------------------------------------|-----------------------------------------------------------------------------------------------------------|---------------------------------|----------------------------------------|----------------------------------------------------------------------------------------------------------------|---------------------------------------------|--------------------------|
| 1       | TC001        | Garbage Detection on Street        | 1. Fly the drone over designated street.<br>2. Capture images and send data to analysis system.<br>3. Process images using TensorFlow model.<br>4. Classify detected objects. | Pre-configured flight path for drone | Drone images of street with visible garbage | Garbage detected with >99% accuracy.                                                                                         | Garbage detected with 99.99% accuracy.      | Pass                    |
| 2       | TC002        | Pothole Detection on Roads         | 1. Drone captures images over roads.<br>2. Analyze images for pothole detection.<br>3. Classify detected potholes by size.<br>4. Notify concern if large potholes found. | Clear weather conditions         | Drone images showing potholes          | Large potholes detected accurately with classification by size.                                                              | Large potholes detected with 99.96% accuracy. | Pass                    |
| 3       | TC003        | Clean Road Identification          | 1. Drone flies along a clean road.<br>2. Capture images and analyze for garbage or potholes.<br>3. Confirm classification as a clean road.     | Drone calibration for clear imaging | Clean road images                       | System recognizes clean roads without misclassification of minor objects.                                                    | Road classified as clean with 99.71% accuracy. | Pass                    |
| 4       | TC004        | Small Pothole Detection and Filtering   | 1. Capture images on roads with small potholes.<br>2. Analyze and classify potholes.<br>3. Verify that notification is not sent for small potholes. | Weather suitable for drone flying | Images with small potholes             | Small potholes detected and correctly filtered out, no notification triggered.                                               | Small potholes detected; no notification sent. | Pass                    |
| 5       | TC005        | Less Garbage Detection and Filtering    | 1. Drone flies over lightly littered street.<br>2. Analyze garbage percentage.<br>3. Confirm that notification is not sent for less garbage (<25% coverage). | Minimum system processing load     | Images with <25% garbage coverage      | Garbage detected but falls below threshold; no notification sent to cleaning personnel.                                      | Detected <25% garbage, no notification triggered. | Pass                    |


## 1. Garbage Detection on Street (TC001)
Scenario: This test case verifies the system's ability to detect garbage on streets accurately.

Steps:

The drone flies over the designated area at scheduled intervals.
It captures images of the streets, which are then processed in the analysis system.
TensorFlow processes the images, identifying any garbage present.
Objects are classified as "garbage" if they meet the confidence threshold.

**Expected Result: Garbage is detected with high accuracy (99% or above), ensuring the system can reliably notify the sanitation team when needed.**

**Actual Result: The system achieved a 99.99% accuracy rate for garbage detection, confirming its effectiveness.**

**Status: Pass**

## 2. Pothole Detection on Roads (TC002)
Scenario: This test evaluates the drone's ability to detect potholes and classify them based on size to prioritize road maintenance.

Steps:

Drone captures images of roads in specified areas.
Images are analyzed for the presence of potholes.
The system classifies detected potholes by size, triggering notifications only for larger potholes.

**Expected Result: Large potholes are accurately identified, and classification by size is correctly applied to prioritize maintenance needs.**

**Actual Result: Large potholes were identified with an accuracy of 99.96%.**

**Status: Pass**

## 3. Clean Road Identification (TC003)
Scenario: This case confirms that the system correctly identifies clean roads, ensuring it does not send unnecessary alerts when no garbage or potholes are present.

Steps:

The drone flies along clean roads and captures images.
Captured images are analyzed for garbage or potholes.
The system verifies the absence of any major objects, classifying the road as clean.

**Expected Result: Clean roads are recognized accurately, with no misclassification of minor objects as garbage or potholes.**

**Actual Result: The road was classified as clean with a 99.71% accuracy rate.**

**Status: Pass**

## 4. Small Pothole Detection and Filtering (TC004)
Scenario: This test checks the system's ability to detect small potholes and avoid unnecessary notifications for minor issues.

Steps:

The drone captures images of roads containing small potholes.
The images are analyzed, and small potholes are correctly identified.
The system ensures that no notifications are sent for small potholes.

**Expected Result: Small potholes are detected and filtered out, with no notifications triggered for minor pothole issues.**

**Actual Result: Small potholes were detected, and no notifications were sent.**

**Status: Pass**

## 5. Less Garbage Detection and Filtering (TC005)
Scenario: This test ensures that streets with less than 25% garbage coverage are identified correctly, so notifications are not sent unnecessarily.

Steps:

The drone captures images of a lightly littered street.
The analysis system calculates the percentage of garbage coverage.
If garbage coverage is below 25%, no notification is sent.

**Expected Result: Streets with less than 25% garbage are correctly classified, and no notification is triggered.**

**Actual Result: Garbage coverage was identified as less than 25%, and no notification was sent.**

**Status: Pass**


