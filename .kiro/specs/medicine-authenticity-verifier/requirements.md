# Requirements Document: Medicine Authenticity Verifier

## Introduction

The Medicine Authenticity Verifier is a mobile application designed to help consumers in India verify the authenticity of medicines instantly using their smartphone camera. The app addresses the critical problem of counterfeit medicines in India, where 20-25% of medicines are fake, resulting in thousands of deaths annually and a ₹4,000-6,000 crore counterfeit market.

The Phase 1 MVP focuses on core verification capabilities: camera-based scanning, OCR for batch number extraction, database matching against authentic medicine records, and a simple Android prototype supporting 100 common medicines.

## Glossary

- **App**: The Medicine Authenticity Verifier mobile application
- **User**: A consumer using the app to verify medicine authenticity
- **Medicine_Package**: Physical packaging of a medicine including strips, boxes, or bottles
- **Batch_Number**: Unique identifier printed on medicine packaging by the manufacturer
- **OCR_Engine**: Optical Character Recognition component that extracts text from images
- **Medicine_Database**: Repository containing authentic medicine records with batch numbers, manufacturers, and product details
- **Verification_Result**: Output indicating whether a medicine is genuine, suspicious, or cannot be verified
- **Camera_Module**: Component that captures images of medicine packages
- **Scan_Session**: Single instance of a user attempting to verify a medicine
- **Confidence_Score**: Numerical value (0-100) indicating the reliability of the verification result
- **Offline_Mode**: Operating state where the app functions without internet connectivity
- **Fake_Report**: User-submitted report flagging a suspected counterfeit medicine

## Requirements

### Requirement 1: Camera-Based Medicine Scanning

**User Story:** As a user, I want to scan medicine packages using my phone camera, so that I can quickly capture the information needed for verification.

#### Acceptance Criteria

1. WHEN a user opens the scan feature, THE Camera_Module SHALL activate and display a live camera preview within 2 seconds
2. WHEN the camera preview is active, THE App SHALL display visual guides to help users align the medicine package correctly
3. WHEN a user captures an image, THE Camera_Module SHALL save the image at minimum 1080p resolution
4. WHEN lighting conditions are poor, THE App SHALL display a warning message to the user
5. WHEN the camera fails to initialize, THE App SHALL display an error message and offer to retry
6. THE Camera_Module SHALL support auto-focus to ensure clear image capture

### Requirement 2: Batch Number Extraction via OCR

**User Story:** As a user, I want the app to automatically read batch numbers from medicine packages, so that I don't have to manually type them.

#### Acceptance Criteria

1. WHEN an image is captured, THE OCR_Engine SHALL extract text from the image within 3 seconds
2. WHEN the OCR_Engine processes an image, THE App SHALL identify and extract the batch number from the recognized text
3. WHEN multiple text segments are detected, THE OCR_Engine SHALL prioritize segments matching batch number patterns
4. WHEN the batch number cannot be extracted, THE App SHALL prompt the user to recapture the image or enter the batch number manually
5. THE OCR_Engine SHALL recognize batch numbers in standard alphanumeric formats used by Indian pharmaceutical manufacturers
6. WHEN text extraction completes, THE App SHALL display the extracted batch number to the user for confirmation

### Requirement 3: Database Matching and Verification

**User Story:** As a user, I want the app to check if the medicine batch number exists in authentic records, so that I can determine if the medicine is genuine.

#### Acceptance Criteria

1. WHEN a batch number is extracted, THE App SHALL query the Medicine_Database for matching records
2. WHEN a matching record is found, THE App SHALL return a Verification_Result indicating "Genuine" with relevant medicine details
3. WHEN no matching record is found, THE App SHALL return a Verification_Result indicating "Suspicious"
4. WHEN the database query completes, THE App SHALL display the Verification_Result within 1 second
5. THE App SHALL include manufacturer name, medicine name, and expiry date in the Verification_Result when available
6. WHEN the Medicine_Database is unavailable, THE App SHALL inform the user that verification cannot be completed

### Requirement 4: Offline Mode Support

**User Story:** As a user in an area with poor connectivity, I want to verify medicines offline, so that I can check authenticity even without internet access.

#### Acceptance Criteria

1. WHEN the app is installed, THE App SHALL download a local copy of the Medicine_Database containing the 100 most common medicines
2. WHEN internet connectivity is unavailable, THE App SHALL operate in Offline_Mode using the local database
3. WHILE in Offline_Mode, THE App SHALL display an indicator showing offline status
4. WHEN connectivity is restored, THE App SHALL synchronize the local Medicine_Database with the server
5. WHILE in Offline_Mode, THE App SHALL perform batch number verification using only locally stored data
6. WHEN a medicine is not found in the local database during Offline_Mode, THE App SHALL inform the user that online verification is required

### Requirement 5: Verification Result Display

**User Story:** As a user, I want to see clear verification results, so that I can quickly understand if the medicine is safe to use.

#### Acceptance Criteria

1. WHEN verification completes, THE App SHALL display the Verification_Result prominently with color-coded indicators (green for genuine, red for suspicious, yellow for uncertain)
2. WHEN displaying a "Genuine" result, THE App SHALL show medicine name, manufacturer, batch number, and expiry date
3. WHEN displaying a "Suspicious" result, THE App SHALL show reasons why the medicine could not be verified
4. THE App SHALL display a Confidence_Score with each Verification_Result
5. WHEN a Verification_Result is displayed, THE App SHALL provide an option to save the result to scan history
6. WHEN a "Suspicious" result is shown, THE App SHALL offer a button to report the fake medicine

### Requirement 6: Scan History Tracking

**User Story:** As a user, I want to view my past medicine scans, so that I can reference previous verification results.

#### Acceptance Criteria

1. WHEN a scan completes, THE App SHALL save the Scan_Session details including timestamp, image, batch number, and Verification_Result
2. WHEN a user accesses scan history, THE App SHALL display a chronological list of past scans
3. WHEN viewing scan history, THE App SHALL show thumbnail images, medicine names, and verification status for each scan
4. WHEN a user selects a historical scan, THE App SHALL display the complete Verification_Result from that session
5. THE App SHALL store scan history locally on the device
6. WHEN storage space is limited, THE App SHALL retain the most recent 50 scans and delete older entries

### Requirement 7: Fake Medicine Reporting

**User Story:** As a user who encounters a suspicious medicine, I want to report it to authorities, so that I can help protect others from counterfeit medicines.

#### Acceptance Criteria

1. WHEN a user initiates a fake medicine report, THE App SHALL collect the medicine image, batch number, purchase location, and seller details
2. WHEN a Fake_Report is submitted, THE App SHALL transmit the report to the server within 5 seconds if connectivity is available
3. WHEN internet connectivity is unavailable, THE App SHALL queue the Fake_Report for transmission when connectivity is restored
4. WHEN a Fake_Report is successfully submitted, THE App SHALL display a confirmation message to the user
5. THE App SHALL allow users to optionally include their contact information in the Fake_Report
6. WHEN submitting a Fake_Report, THE App SHALL validate that required fields (image, batch number) are present

### Requirement 8: Medicine Database Management

**User Story:** As a system administrator, I want to maintain an accurate database of authentic medicines, so that users receive reliable verification results.

#### Acceptance Criteria

1. THE Medicine_Database SHALL store records for at least 100 common medicines in Phase 1
2. WHEN a new medicine record is added, THE Medicine_Database SHALL validate that batch number, manufacturer, and medicine name are present
3. THE Medicine_Database SHALL support querying by batch number with response time under 500 milliseconds
4. WHEN the database is updated, THE App SHALL download incremental updates rather than the entire database
5. THE Medicine_Database SHALL include fields for batch number, medicine name, manufacturer, expiry date, and MRP
6. WHEN duplicate batch numbers are detected, THE Medicine_Database SHALL flag them as suspicious

### Requirement 9: User Interface and Accessibility

**User Story:** As a user with limited technical skills, I want a simple and intuitive interface, so that I can easily verify medicines without confusion.

#### Acceptance Criteria

1. WHEN the app launches, THE App SHALL display a home screen with a prominent "Scan Medicine" button
2. THE App SHALL use simple language and avoid technical jargon in all user-facing text
3. WHEN displaying verification results, THE App SHALL use icons and colors in addition to text to convey status
4. THE App SHALL support text size adjustment for users with visual impairments
5. WHEN errors occur, THE App SHALL display clear, actionable error messages
6. THE App SHALL complete the entire scan-to-result flow in maximum 10 seconds under normal conditions

### Requirement 10: Data Privacy and Security

**User Story:** As a user, I want my scan history and personal data to be protected, so that my privacy is maintained.

#### Acceptance Criteria

1. THE App SHALL store all scan history data locally on the device with encryption
2. WHEN transmitting data to the server, THE App SHALL use HTTPS encryption
3. THE App SHALL NOT collect or transmit personally identifiable information without explicit user consent
4. WHEN a user uninstalls the app, THE App SHALL provide an option to delete all locally stored data
5. THE App SHALL NOT share user data with third parties without explicit user permission
6. WHEN accessing the camera, THE App SHALL request and verify camera permissions from the operating system
