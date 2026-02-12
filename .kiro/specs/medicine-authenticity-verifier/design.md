# Design Document: Medicine Authenticity Verifier

## Overview

The Medicine Authenticity Verifier is an Android mobile application that enables consumers to verify medicine authenticity through camera-based scanning and intelligent verification. The Phase 1 MVP focuses on core functionality: capturing medicine package images, extracting batch numbers via OCR, matching against an authentic medicine database, and providing instant verification results.

The system architecture follows a layered approach with clear separation between UI, business logic, data access, and external services. The app supports both online and offline modes, ensuring usability in areas with poor connectivity.

### Key Design Principles

1. **Simplicity First**: Minimize user steps from scan to result (target: 3 taps maximum)
2. **Offline-First Architecture**: Core verification works without internet connectivity
3. **Fast Feedback**: Complete scan-to-result flow in under 10 seconds
4. **Privacy by Design**: All sensitive data encrypted and stored locally
5. **Extensibility**: Architecture supports future addition of advanced verification layers (visual AI, barcode scanning, price intelligence)

## Architecture

The application follows a clean architecture pattern with the following layers:

```
┌─────────────────────────────────────────────────────────┐
│                     Presentation Layer                   │
│  (Activities, Fragments, ViewModels, UI Components)     │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                      Domain Layer                        │
│     (Use Cases, Business Logic, Domain Models)          │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                       Data Layer                         │
│  (Repositories, Local DB, Remote API, OCR Engine)       │
└─────────────────────────────────────────────────────────┘
```

### Component Diagram

```mermaid
graph TB
    UI[UI Layer]
    Camera[Camera Module]
    OCR[OCR Engine]
    Verifier[Verification Engine]
    LocalDB[(Local Database)]
    RemoteAPI[Remote API]
    Storage[Local Storage]
    
    UI --> Camera
    UI --> Verifier
    Camera --> OCR
    OCR --> Verifier
    Verifier --> LocalDB
    Verifier --> RemoteAPI
    Verifier --> Storage
    
    style UI fill:#e1f5ff
    style Verifier fill:#fff4e1
    style LocalDB fill:#e8f5e9
    style RemoteAPI fill:#f3e5f5
```

## Components and Interfaces

### 1. Camera Module

**Responsibility**: Capture high-quality images of medicine packages with user guidance.

**Interface**:
```kotlin
interface CameraModule {
    // Initialize camera and return preview stream
    fun initializeCamera(context: Context): Result<CameraPreview>
    
    // Capture image with specified quality settings
    fun captureImage(quality: ImageQuality): Result<CapturedImage>
    
    // Check if lighting conditions are adequate
    fun checkLightingConditions(): LightingStatus
    
    // Release camera resources
    fun release()
}

data class CapturedImage(
    val bitmap: Bitmap,
    val timestamp: Long,
    val resolution: Resolution,
    val metadata: ImageMetadata
)

enum class LightingStatus {
    ADEQUATE, TOO_DARK, TOO_BRIGHT
}

enum class ImageQuality {
    STANDARD_1080P, HIGH_4K
}
```

**Implementation Notes**:
- Uses Android CameraX API for compatibility across devices
- Implements auto-focus with tap-to-focus support
- Provides visual alignment guides (overlay rectangle)
- Monitors lighting conditions using image histogram analysis
- Captures images at 1080p minimum resolution
- Handles camera permission requests and errors gracefully

### 2. OCR Engine

**Responsibility**: Extract text from medicine package images and identify batch numbers.

**Interface**:
```kotlin
interface OCREngine {
    // Extract all text from image
    fun extractText(image: CapturedImage): Result<ExtractedText>
    
    // Identify batch number from extracted text
    fun identifyBatchNumber(extractedText: ExtractedText): Result<BatchNumber>
    
    // Validate batch number format
    fun validateBatchNumberFormat(batchNumber: String): Boolean
}

data class ExtractedText(
    val fullText: String,
    val textBlocks: List<TextBlock>,
    val confidence: Float
)

data class TextBlock(
    val text: String,
    val boundingBox: Rect,
    val confidence: Float
)

data class BatchNumber(
    val value: String,
    val confidence: Float,
    val location: Rect
)
```

**Implementation Notes**:
- Uses Google ML Kit Text Recognition API for on-device OCR
- Implements batch number pattern matching using regex:
  - Common patterns: `[A-Z0-9]{6,12}`, `BATCH: [A-Z0-9]+`, `B.NO: [A-Z0-9]+`
- Preprocesses images (grayscale conversion, contrast enhancement) for better OCR accuracy
- Returns confidence scores for extracted text
- Handles multiple text orientations
- Completes text extraction within 3 seconds

### 3. Verification Engine

**Responsibility**: Verify medicine authenticity by matching batch numbers against the database and generating verification results.

**Interface**:
```kotlin
interface VerificationEngine {
    // Verify medicine using batch number
    suspend fun verifyMedicine(
        batchNumber: BatchNumber,
        image: CapturedImage
    ): Result<VerificationResult>
    
    // Check if offline mode is active
    fun isOfflineMode(): Boolean
    
    // Get verification confidence score
    fun calculateConfidenceScore(
        batchMatch: Boolean,
        ocrConfidence: Float
    ): Int
}

data class VerificationResult(
    val status: VerificationStatus,
    val confidenceScore: Int,
    val medicineDetails: MedicineDetails?,
    val timestamp: Long,
    val verificationMethod: VerificationMethod
)

enum class VerificationStatus {
    GENUINE, SUSPICIOUS, UNCERTAIN, ERROR
}

enum class VerificationMethod {
    ONLINE_DATABASE, OFFLINE_DATABASE, MANUAL_ENTRY
}

data class MedicineDetails(
    val name: String,
    val manufacturer: String,
    val batchNumber: String,
    val expiryDate: String?,
    val mrp: Double?
)
```

**Implementation Notes**:
- Queries local database first, then remote API if online
- Implements timeout handling (5 seconds for remote queries)
- Calculates confidence score based on:
  - OCR confidence (40% weight)
  - Database match quality (60% weight)
- Handles edge cases: expired medicines, duplicate batch numbers
- Caches recent verification results for faster repeat scans
- Implements retry logic for network failures

### 4. Medicine Repository

**Responsibility**: Manage access to medicine data from both local and remote sources.

**Interface**:
```kotlin
interface MedicineRepository {
    // Query medicine by batch number
    suspend fun findByBatchNumber(batchNumber: String): Result<Medicine?>
    
    // Sync local database with remote
    suspend fun syncDatabase(): Result<SyncStatus>
    
    // Get local database status
    fun getLocalDatabaseInfo(): DatabaseInfo
    
    // Download initial database
    suspend fun downloadInitialDatabase(): Result<Unit>
}

data class Medicine(
    val id: String,
    val name: String,
    val manufacturer: String,
    val batchNumber: String,
    val expiryDate: String,
    val mrp: Double,
    val lastUpdated: Long
)

data class SyncStatus(
    val recordsUpdated: Int,
    val recordsAdded: Int,
    val lastSyncTime: Long
)

data class DatabaseInfo(
    val totalRecords: Int,
    val lastSyncTime: Long,
    val databaseVersion: Int,
    val sizeInMB: Double
)
```

**Implementation Notes**:
- Uses Room database for local storage
- Implements incremental sync (only downloads changes since last sync)
- Stores 100 most common medicines locally for offline mode
- Indexes batch_number column for fast queries (<500ms)
- Implements database versioning for schema migrations
- Compresses database using SQLite compression
- Handles database corruption with automatic rebuild

### 5. Scan History Manager

**Responsibility**: Store and retrieve past scan sessions locally.

**Interface**:
```kotlin
interface ScanHistoryManager {
    // Save scan session
    suspend fun saveScan(scanSession: ScanSession): Result<Unit>
    
    // Get all scan history
    suspend fun getAllScans(): Result<List<ScanSession>>
    
    // Get scan by ID
    suspend fun getScanById(id: String): Result<ScanSession?>
    
    // Delete old scans (keep most recent 50)
    suspend fun pruneOldScans(): Result<Int>
    
    // Clear all history
    suspend fun clearAllHistory(): Result<Unit>
}

data class ScanSession(
    val id: String,
    val timestamp: Long,
    val imagePath: String,
    val batchNumber: String,
    val verificationResult: VerificationResult,
    val location: String?
)
```

**Implementation Notes**:
- Stores scan images in app-private storage
- Encrypts sensitive data using Android Keystore
- Implements automatic pruning (keeps 50 most recent scans)
- Compresses images to reduce storage footprint
- Provides fast retrieval with indexed queries
- Handles storage permission errors gracefully

### 6. Fake Report Manager

**Responsibility**: Collect and submit fake medicine reports to the server.

**Interface**:
```kotlin
interface FakeReportManager {
    // Submit fake medicine report
    suspend fun submitReport(report: FakeReport): Result<ReportSubmission>
    
    // Queue report for later submission (offline mode)
    suspend fun queueReport(report: FakeReport): Result<Unit>
    
    // Retry pending reports
    suspend fun retryPendingReports(): Result<Int>
    
    // Get pending report count
    fun getPendingReportCount(): Int
}

data class FakeReport(
    val id: String,
    val timestamp: Long,
    val imagePath: String,
    val batchNumber: String,
    val purchaseLocation: String?,
    val sellerDetails: String?,
    val userContact: String?,
    val additionalNotes: String?
)

data class ReportSubmission(
    val reportId: String,
    val submittedAt: Long,
    val serverConfirmation: String
)
```

**Implementation Notes**:
- Queues reports locally when offline
- Implements background sync when connectivity restored
- Validates required fields before submission
- Compresses images before upload
- Implements retry logic with exponential backoff
- Provides submission status tracking

## Data Models

### Core Domain Models

```kotlin
// Medicine entity stored in local database
@Entity(tableName = "medicines")
data class MedicineEntity(
    @PrimaryKey val id: String,
    @ColumnInfo(name = "name") val name: String,
    @ColumnInfo(name = "manufacturer") val manufacturer: String,
    @ColumnInfo(name = "batch_number", index = true) val batchNumber: String,
    @ColumnInfo(name = "expiry_date") val expiryDate: String,
    @ColumnInfo(name = "mrp") val mrp: Double,
    @ColumnInfo(name = "last_updated") val lastUpdated: Long
)

// Scan session entity stored locally
@Entity(tableName = "scan_history")
data class ScanSessionEntity(
    @PrimaryKey val id: String,
    @ColumnInfo(name = "timestamp") val timestamp: Long,
    @ColumnInfo(name = "image_path") val imagePath: String,
    @ColumnInfo(name = "batch_number") val batchNumber: String,
    @ColumnInfo(name = "verification_status") val verificationStatus: String,
    @ColumnInfo(name = "confidence_score") val confidenceScore: Int,
    @ColumnInfo(name = "medicine_name") val medicineName: String?,
    @ColumnInfo(name = "manufacturer") val manufacturer: String?
)

// Fake report entity for queued reports
@Entity(tableName = "fake_reports")
data class FakeReportEntity(
    @PrimaryKey val id: String,
    @ColumnInfo(name = "timestamp") val timestamp: Long,
    @ColumnInfo(name = "image_path") val imagePath: String,
    @ColumnInfo(name = "batch_number") val batchNumber: String,
    @ColumnInfo(name = "purchase_location") val purchaseLocation: String?,
    @ColumnInfo(name = "seller_details") val sellerDetails: String?,
    @ColumnInfo(name = "user_contact") val userContact: String?,
    @ColumnInfo(name = "additional_notes") val additionalNotes: String?,
    @ColumnInfo(name = "submission_status") val submissionStatus: String,
    @ColumnInfo(name = "retry_count") val retryCount: Int
)
```

### Database Schema

```sql
-- Medicines table
CREATE TABLE medicines (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    manufacturer TEXT NOT NULL,
    batch_number TEXT NOT NULL,
    expiry_date TEXT NOT NULL,
    mrp REAL NOT NULL,
    last_updated INTEGER NOT NULL
);

CREATE INDEX idx_batch_number ON medicines(batch_number);

-- Scan history table
CREATE TABLE scan_history (
    id TEXT PRIMARY KEY,
    timestamp INTEGER NOT NULL,
    image_path TEXT NOT NULL,
    batch_number TEXT NOT NULL,
    verification_status TEXT NOT NULL,
    confidence_score INTEGER NOT NULL,
    medicine_name TEXT,
    manufacturer TEXT
);

CREATE INDEX idx_timestamp ON scan_history(timestamp DESC);

-- Fake reports table
CREATE TABLE fake_reports (
    id TEXT PRIMARY KEY,
    timestamp INTEGER NOT NULL,
    image_path TEXT NOT NULL,
    batch_number TEXT NOT NULL,
    purchase_location TEXT,
    seller_details TEXT,
    user_contact TEXT,
    additional_notes TEXT,
    submission_status TEXT NOT NULL,
    retry_count INTEGER NOT NULL DEFAULT 0
);

CREATE INDEX idx_submission_status ON fake_reports(submission_status);
```

### API Data Transfer Objects

```kotlin
// Request to verify medicine via remote API
data class VerificationRequest(
    val batchNumber: String,
    val timestamp: Long,
    val deviceId: String
)

// Response from remote verification API
data class VerificationResponse(
    val found: Boolean,
    val medicine: MedicineDTO?,
    val isDuplicate: Boolean,
    val message: String?
)

data class MedicineDTO(
    val id: String,
    val name: String,
    val manufacturer: String,
    val batchNumber: String,
    val expiryDate: String,
    val mrp: Double
)

// Request to submit fake report
data class FakeReportRequest(
    val reportId: String,
    val timestamp: Long,
    val batchNumber: String,
    val imageBase64: String,
    val purchaseLocation: String?,
    val sellerDetails: String?,
    val userContact: String?,
    val additionalNotes: String?
)

// Response from fake report submission
data class FakeReportResponse(
    val success: Boolean,
    val reportId: String,
    val confirmationCode: String,
    val message: String
)

// Database sync request
data class SyncRequest(
    val lastSyncTimestamp: Long,
    val deviceId: String
)

// Database sync response
data class SyncResponse(
    val medicines: List<MedicineDTO>,
    val deletedIds: List<String>,
    val serverTimestamp: Long
)
```


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Camera Module Properties

**Property 1: Camera initialization timing**
*For any* scan initiation request, the camera preview should be displayed within 2 seconds of activation.
**Validates: Requirements 1.1**

**Property 2: Visual guides presence**
*For any* active camera preview state, the UI should display alignment guides to help users position the medicine package.
**Validates: Requirements 1.2**

**Property 3: Image resolution guarantee**
*For any* captured image, the resolution should be at least 1080p (1920x1080 pixels).
**Validates: Requirements 1.3**

**Property 4: Poor lighting detection**
*For any* image with inadequate lighting conditions (histogram analysis showing >70% dark pixels), the app should display a warning message.
**Validates: Requirements 1.4**

### OCR Engine Properties

**Property 5: OCR processing timing**
*For any* captured image, text extraction should complete within 3 seconds.
**Validates: Requirements 2.1**

**Property 6: Batch number extraction**
*For any* extracted text containing a valid batch number pattern, the OCR engine should identify and extract the batch number.
**Validates: Requirements 2.2**

**Property 7: Batch number pattern prioritization**
*For any* extracted text containing multiple text segments, segments matching batch number patterns should be prioritized over non-matching segments.
**Validates: Requirements 2.3**

**Property 8: Batch number format recognition**
*For any* batch number in standard Indian pharmaceutical formats (alphanumeric 6-12 characters), the OCR engine should successfully recognize it.
**Validates: Requirements 2.5**

**Property 9: Extracted batch number display**
*For any* successful text extraction, the UI should display the extracted batch number for user confirmation.
**Validates: Requirements 2.6**

### Verification Engine Properties

**Property 10: Database match returns genuine status**
*For any* batch number that exists in the Medicine_Database, the verification result should indicate "Genuine" status with medicine details (name, manufacturer, expiry date).
**Validates: Requirements 3.2, 3.5**

**Property 11: Database non-match returns suspicious status**
*For any* batch number that does not exist in the Medicine_Database, the verification result should indicate "Suspicious" status.
**Validates: Requirements 3.3**

**Property 12: Verification result display timing**
*For any* completed database query, the verification result should be displayed within 1 second.
**Validates: Requirements 3.4**

### Offline Mode Properties

**Property 13: Offline mode activation**
*For any* state where internet connectivity is unavailable, the app should operate in offline mode using the local database.
**Validates: Requirements 4.2**

**Property 14: Offline indicator display**
*For any* offline mode state, the UI should display an offline status indicator.
**Validates: Requirements 4.3**

**Property 15: Connectivity restoration sync**
*For any* transition from offline to online state, the app should trigger database synchronization with the server.
**Validates: Requirements 4.4**

**Property 16: Offline verification uses local data only**
*For any* verification performed in offline mode, no network requests should be made and only local database should be queried.
**Validates: Requirements 4.5**

### Result Display Properties

**Property 17: Color-coded status indicators**
*For any* verification result, the UI should display color-coded indicators (green for genuine, red for suspicious, yellow for uncertain).
**Validates: Requirements 5.1**

**Property 18: Genuine result completeness**
*For any* genuine verification result, the UI should display medicine name, manufacturer, batch number, expiry date, confidence score, and save option.
**Validates: Requirements 5.2, 5.4, 5.5**

**Property 19: Suspicious result completeness**
*For any* suspicious verification result, the UI should display reasons for suspicion, confidence score, save option, and report button.
**Validates: Requirements 5.3, 5.4, 5.5, 5.6**

### Scan History Properties

**Property 20: Scan persistence**
*For any* completed scan, the scan session details (timestamp, image, batch number, verification result) should be saved to local storage.
**Validates: Requirements 6.1**

**Property 21: Chronological history ordering**
*For any* scan history retrieval, scans should be displayed in reverse chronological order (most recent first).
**Validates: Requirements 6.2**

**Property 22: History display completeness**
*For any* scan in history, the list view should show thumbnail image, medicine name, and verification status, and selecting it should display the complete verification result.
**Validates: Requirements 6.3, 6.4**

**Property 23: History pruning**
*For any* state where more than 50 scans exist, the app should retain only the 50 most recent scans and delete older entries.
**Validates: Requirements 6.6**

### Fake Report Properties

**Property 24: Report data collection**
*For any* fake medicine report initiation, the report should collect medicine image, batch number, purchase location, and seller details.
**Validates: Requirements 7.1**

**Property 25: Report submission timing**
*For any* fake report submission with available connectivity, the report should be transmitted to the server within 5 seconds.
**Validates: Requirements 7.2**

**Property 26: Offline report queuing**
*For any* fake report submission without connectivity, the report should be queued locally and transmitted when connectivity is restored.
**Validates: Requirements 7.3**

**Property 27: Report confirmation display**
*For any* successfully submitted fake report, the UI should display a confirmation message.
**Validates: Requirements 7.4**

**Property 28: Optional contact information**
*For any* fake report, submission should succeed whether or not contact information is included.
**Validates: Requirements 7.5**

**Property 29: Report field validation**
*For any* fake report submission attempt, the app should validate that required fields (image, batch number) are present and reject submissions missing these fields.
**Validates: Requirements 7.6**

### Database Management Properties

**Property 30: Database record validation**
*For any* medicine record addition attempt, the database should validate that batch number, manufacturer, and medicine name are present and reject records missing these fields.
**Validates: Requirements 8.2**

**Property 31: Query performance**
*For any* batch number query, the database should return results within 500 milliseconds.
**Validates: Requirements 8.3**

**Property 32: Incremental sync**
*For any* database update operation, only records modified since the last sync timestamp should be downloaded, not the entire database.
**Validates: Requirements 8.4**

**Property 33: Database schema completeness**
*For any* medicine record in the database, it should include fields for batch number, medicine name, manufacturer, expiry date, and MRP.
**Validates: Requirements 8.5**

**Property 34: Duplicate batch number detection**
*For any* batch number that appears multiple times in the database, the system should flag it as suspicious.
**Validates: Requirements 8.6**

### User Interface Properties

**Property 35: Result visual indicators**
*For any* verification result display, the UI should include both icons and color indicators in addition to text.
**Validates: Requirements 9.3**

**Property 36: End-to-end timing**
*For any* complete scan-to-result flow under normal conditions, the total time from scan initiation to result display should not exceed 10 seconds.
**Validates: Requirements 9.6**

### Security and Privacy Properties

**Property 37: Scan history encryption**
*For any* scan history data stored locally, the data should be encrypted using Android Keystore encryption.
**Validates: Requirements 10.1**

**Property 38: HTTPS for network transmission**
*For any* data transmission to the server, the connection should use HTTPS protocol.
**Validates: Requirements 10.2**

**Property 39: PII consent requirement**
*For any* transmission of personally identifiable information, the data should only be sent if explicit user consent has been granted.
**Validates: Requirements 10.3**

**Property 40: Third-party sharing restriction**
*For any* user data, it should not be shared with third-party services unless explicit user permission has been granted.
**Validates: Requirements 10.5**

**Property 41: Camera permission request**
*For any* camera access attempt, the app should request camera permissions from the operating system before accessing the camera.
**Validates: Requirements 10.6**

## Error Handling

The application implements comprehensive error handling across all components:

### Camera Errors

**Camera Initialization Failure**:
- Display user-friendly error message: "Unable to access camera. Please check permissions."
- Provide "Retry" button to attempt reinitialization
- Offer "Enter Manually" option to bypass camera and type batch number
- Log error details for debugging

**Poor Image Quality**:
- Detect blurry images using Laplacian variance
- Display message: "Image is blurry. Please hold steady and try again."
- Provide visual feedback (red border) when image quality is insufficient

**Insufficient Lighting**:
- Analyze image histogram to detect dark images
- Display message: "Lighting is too dark. Please move to a brighter area."
- Suggest enabling device flashlight

### OCR Errors

**Text Extraction Failure**:
- Retry OCR processing up to 2 times with different preprocessing
- If still failing, display: "Unable to read text. Please recapture or enter batch number manually."
- Provide manual entry fallback

**Batch Number Not Found**:
- Display: "Batch number not detected. Please ensure the package is clearly visible."
- Highlight expected batch number location on screen
- Offer manual entry option

**Low Confidence Extraction**:
- When OCR confidence < 70%, display extracted text with warning
- Ask user to confirm or correct the batch number
- Provide edit functionality

### Database Errors

**Network Timeout**:
- Implement 5-second timeout for remote queries
- Fallback to local database if available
- Display: "Network slow. Using offline database."

**Database Unavailable**:
- Catch database connection errors
- Display: "Verification service temporarily unavailable. Please try again later."
- Queue verification request for retry

**Sync Failure**:
- Implement exponential backoff retry (1s, 2s, 4s, 8s)
- Display: "Unable to sync database. Will retry automatically."
- Continue using stale local database

### Storage Errors

**Insufficient Storage**:
- Check available storage before saving scans
- If < 50MB available, trigger automatic pruning
- Display: "Storage low. Older scans have been removed."

**Encryption Failure**:
- Catch encryption errors during save
- Fallback to unencrypted storage with user warning
- Log error for investigation

### Network Errors

**Report Submission Failure**:
- Queue report locally if submission fails
- Display: "Report saved. Will be submitted when online."
- Implement background retry with WorkManager

**API Error Responses**:
- Parse error codes from server (400, 401, 403, 500, 503)
- Display appropriate user messages
- Log full error details for debugging

### General Error Handling Principles

1. **Never crash**: Catch all exceptions and provide graceful degradation
2. **User-friendly messages**: Avoid technical jargon in error messages
3. **Actionable guidance**: Always suggest next steps to the user
4. **Fallback options**: Provide alternative paths when primary flow fails
5. **Logging**: Log all errors with context for debugging
6. **Retry logic**: Implement smart retries with exponential backoff
7. **Offline resilience**: Queue operations for later when offline

## Testing Strategy

The Medicine Authenticity Verifier requires a comprehensive testing approach combining unit tests, property-based tests, and integration tests to ensure correctness, reliability, and performance.

### Testing Framework Selection

**Unit Testing**: JUnit 5 for Kotlin/Android
**Property-Based Testing**: Kotest Property Testing framework
**UI Testing**: Espresso for Android UI tests
**Mocking**: MockK for Kotlin mocking

### Property-Based Testing Approach

Property-based tests validate universal properties across many generated inputs. Each property test should:
- Run minimum 100 iterations with randomized inputs
- Reference the design document property number
- Use tag format: **Feature: medicine-authenticity-verifier, Property {number}: {property_text}**

**Example Property Test Structure**:
```kotlin
@Test
fun `Property 3: Image resolution guarantee`() = runTest {
    // Feature: medicine-authenticity-verifier, Property 3
    // For any captured image, resolution should be >= 1080p
    
    checkAll(100, Arb.captureRequest()) { request ->
        val image = cameraModule.captureImage(request)
        
        image.resolution.width shouldBeGreaterThanOrEqual 1920
        image.resolution.height shouldBeGreaterThanOrEqual 1080
    }
}
```

### Unit Testing Approach

Unit tests focus on specific examples, edge cases, and error conditions:

**Camera Module Tests**:
- Test camera initialization with valid/invalid permissions
- Test image capture with various quality settings
- Test lighting condition detection with sample images
- Test error handling for camera failures

**OCR Engine Tests**:
- Test batch number extraction with sample medicine images
- Test pattern matching with various batch number formats
- Test handling of images with no text
- Test confidence score calculation

**Verification Engine Tests**:
- Test database matching with known batch numbers
- Test suspicious result for unknown batch numbers
- Test confidence score calculation logic
- Test offline/online mode switching

**Repository Tests**:
- Test database queries with various batch numbers
- Test sync logic with mock server responses
- Test incremental update downloads
- Test database pruning logic

### Integration Testing

**End-to-End Scan Flow**:
- Test complete flow: camera → OCR → verification → result display
- Verify timing requirements (< 10 seconds total)
- Test with real medicine package images
- Verify UI state transitions

**Offline Mode Integration**:
- Test scan flow with network disabled
- Verify local database usage
- Test sync when connectivity restored
- Verify offline indicator display

**Report Submission Flow**:
- Test report creation and submission
- Test offline queuing and retry
- Verify confirmation display
- Test with various network conditions

### Test Data Generation

**Property Test Generators**:
```kotlin
// Generate random batch numbers in valid formats
fun Arb.Companion.batchNumber(): Arb<String> = 
    Arb.string(6..12, Codepoint.alphanumeric())

// Generate random medicine records
fun Arb.Companion.medicine(): Arb<Medicine> = arbitrary {
    Medicine(
        id = Arb.uuid().bind().toString(),
        name = Arb.string(10..50).bind(),
        manufacturer = Arb.string(10..30).bind(),
        batchNumber = Arb.batchNumber().bind(),
        expiryDate = Arb.futureDate().bind(),
        mrp = Arb.double(10.0, 10000.0).bind()
    )
}

// Generate random captured images
fun Arb.Companion.capturedImage(): Arb<CapturedImage> = arbitrary {
    CapturedImage(
        bitmap = Arb.bitmap(1920..4096, 1080..2160).bind(),
        timestamp = Arb.long(0..System.currentTimeMillis()).bind(),
        resolution = Resolution(1920, 1080),
        metadata = Arb.imageMetadata().bind()
    )
}
```

### Performance Testing

**Timing Properties**:
- Property 1: Camera initialization < 2 seconds
- Property 5: OCR processing < 3 seconds
- Property 12: Result display < 1 second
- Property 25: Report submission < 5 seconds
- Property 31: Database query < 500 milliseconds
- Property 36: End-to-end flow < 10 seconds

Each timing property should be tested with:
- Multiple iterations (minimum 100)
- Various device capabilities (simulated)
- Different network conditions
- Statistical analysis (mean, p95, p99)

### Edge Case Testing

**Critical Edge Cases**:
- Empty or corrupted images
- Batch numbers at image boundaries
- Multiple batch numbers in single image
- Expired medicines
- Duplicate batch numbers
- Database with 0 records
- Database with 10,000+ records
- Network timeout scenarios
- Storage full scenarios
- Concurrent scan requests

### Test Coverage Goals

- **Unit Test Coverage**: Minimum 80% code coverage
- **Property Test Coverage**: All 41 correctness properties implemented
- **Integration Test Coverage**: All critical user flows
- **UI Test Coverage**: All major screens and interactions

### Continuous Testing

**Pre-commit Hooks**:
- Run unit tests
- Run fast property tests (10 iterations)

**CI/CD Pipeline**:
- Run full unit test suite
- Run full property tests (100 iterations)
- Run integration tests
- Generate coverage reports
- Performance regression tests

### Test Organization

```
app/src/test/
├── unit/
│   ├── camera/
│   │   ├── CameraModuleTest.kt
│   │   └── LightingDetectionTest.kt
│   ├── ocr/
│   │   ├── OCREngineTest.kt
│   │   └── BatchNumberExtractionTest.kt
│   ├── verification/
│   │   ├── VerificationEngineTest.kt
│   │   └── ConfidenceScoreTest.kt
│   └── repository/
│       ├── MedicineRepositoryTest.kt
│       └── SyncLogicTest.kt
├── property/
│   ├── CameraPropertiesTest.kt
│   ├── OCRPropertiesTest.kt
│   ├── VerificationPropertiesTest.kt
│   ├── OfflineModePropertiesTest.kt
│   ├── HistoryPropertiesTest.kt
│   ├── ReportPropertiesTest.kt
│   ├── DatabasePropertiesTest.kt
│   └── SecurityPropertiesTest.kt
└── integration/
    ├── ScanFlowIntegrationTest.kt
    ├── OfflineModeIntegrationTest.kt
    └── ReportFlowIntegrationTest.kt
```

### Testing Best Practices

1. **Property tests handle broad coverage**: Use property tests to verify behavior across many inputs
2. **Unit tests handle specific cases**: Use unit tests for concrete examples and edge cases
3. **Keep tests fast**: Unit tests should run in milliseconds, property tests in seconds
4. **Test behavior, not implementation**: Focus on observable outcomes, not internal details
5. **Use realistic test data**: Generate test data that resembles real medicine packages
6. **Test error paths**: Ensure error handling is thoroughly tested
7. **Avoid test interdependence**: Each test should be independent and isolated
8. **Clear test names**: Use descriptive names that explain what is being tested
9. **Minimal assertions**: Each test should verify one specific behavior
10. **Continuous refinement**: Update tests as requirements evolve
