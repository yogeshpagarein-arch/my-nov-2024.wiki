# File Sharing Implementation Plan - OneOOne Chat Application

## 📋 Executive Summary

This document outlines the implementation plan for adding file sharing capabilities (images and documents) to the OneOOne chat application. The implementation will support secure file uploads, real-time notifications, and seamless integration with existing messaging infrastructure.

## 🎯 Feature Requirements

### Core Features
- **Image Sharing**: Upload and display images (JPEG, PNG, GIF, WebP)
- **Document Sharing**: Upload and download documents (PDF, DOC, DOCX, TXT, etc.)
- **File Preview**: In-chat preview for images, download links for documents
- **Progress Indicators**: Upload/download progress tracking
- **File Validation**: Size limits, type restrictions, virus scanning
- **Mobile Support**: Camera capture and gallery selection

### Technical Requirements
- **Maximum File Size**: 1MB per file (Database storage optimized)
- **Supported Formats**: 
  - Images: .jpg, .jpeg, .png, .gif, .webp, .bmp
  - Documents: .pdf, .doc, .docx, .txt, .rtf (small documents only)
- **Storage**: SQL Server Database (Binary data)
- **Security**: Access control, file type validation
- **Performance**: Base64 encoding, thumbnail generation, caching

## 🏗️ Architecture Overview

### Backend Components

```
┌─────────────────────────────────────────────────────────────┐
│                    FILE SHARING ARCHITECTURE                │
└─────────────────────────────────────────────────────────────┘

┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   File Upload   │    │   Database      │    │  File Delivery  │
│   Controller    │───▶│   Storage       │───▶│   Controller    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Validation    │    │  Binary Data +  │    │   Access        │
│   & Security    │    │   Metadata      │    │   Control       │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Database Schema Updates

#### New Table: `tbl_chatfile`
```sql
CREATE TABLE tbl_chatfile (
    ChatFileId bigint unsigned AUTO_INCREMENT PRIMARY KEY,
    ChatMessageId bigint unsigned NOT NULL,
    OriginalFileName varchar(255) NOT NULL,
    FileSize bigint NOT NULL,
    FileType varchar(10) NOT NULL, -- 'Image' or 'Document'
    MimeType varchar(100) NOT NULL,
    FileExtension varchar(10) NOT NULL,
    FileData longblob NOT NULL, -- Binary file data (< 1MB)
    ThumbnailData longblob, -- Thumbnail binary data (for images)
    UploadedDate timestamp DEFAULT CURRENT_TIMESTAMP,
    IsActive tinyint(1) DEFAULT 1,
    
    CONSTRAINT FK_ChatFile_ChatMessage 
        FOREIGN KEY (ChatMessageId) REFERENCES tbl_chatmessage(ChatMessageId),
    
    -- Ensure file size limit
    CONSTRAINT CK_ChatFile_FileSize CHECK (FileSize <= 1048576) -- 1MB limit
);

-- Indexes for performance
CREATE INDEX IX_ChatFile_ChatMessageId ON tbl_chatfile(ChatMessageId);
CREATE INDEX IX_ChatFile_FileType ON tbl_chatfile(FileType);
CREATE INDEX IX_ChatFile_UploadedDate ON tbl_chatfile(UploadedDate);
```

#### Updated Table: `tbl_chatmessage` (Existing Structure)
Your existing table already has file support columns:
```sql
-- Existing columns we'll use:
-- MessageType varchar(20) DEFAULT 'Text'  -- Already supports 'File', 'Image'
-- FileUrl varchar(500) DEFAULT NULL      -- We'll store API endpoint here
-- FileName varchar(255) DEFAULT NULL     -- Original filename
-- FileSize bigint DEFAULT NULL           -- File size in bytes

-- Optional: Add attachment flag for easier querying
ALTER TABLE tbl_chatmessage ADD COLUMN
    HasAttachment tinyint(1) GENERATED ALWAYS AS (
        CASE WHEN FileUrl IS NOT NULL THEN 1 ELSE 0 END
    ) STORED;

-- Add index for attachment queries
CREATE INDEX idx_chatmessage_hasattachment ON tbl_chatmessage(HasAttachment);
```

## 🔧 Implementation Phases

### Phase 1: Backend Infrastructure (Week 1)

#### 1.1 File Upload Controller
```csharp
[ApiController]
[Route("api/[controller]")]
public class FileController : ControllerBase
{
    // POST /api/File/upload
    [HttpPost("upload")]
    public async Task<ActionResult<FileUploadResponse>> UploadFileAsync(
        [FromForm] FileUploadRequest request)
    
    // GET /api/File/{fileId}
    [HttpGet("{fileId}")]
    public async Task<ActionResult> GetFileAsync(string fileId)
    
    // GET /api/File/{fileId}/thumbnail
    [HttpGet("{fileId}/thumbnail")]
    public async Task<ActionResult> GetThumbnailAsync(string fileId)
}
```

#### 1.2 File Upload Request Model
```csharp
public class FileUploadRequest
{
    public IFormFile File { get; set; }
    public ulong ChatRoomId { get; set; }
    public ulong SenderAppUserId { get; set; }
    public ulong RecipientAppUserId { get; set; }
    public string MessageContent { get; set; } = "";
    public ulong RequestingUserId { get; set; }
}

public class FileUploadResponse
{
    public bool IsSuccess { get; set; }
    public string Message { get; set; }
    public ChatMessage ChatMessage { get; set; }
    public FileMetadata FileInfo { get; set; }
}

public class FileMetadata
{
    public long ChatFileId { get; set; }
    public string OriginalFileName { get; set; }
    public long FileSize { get; set; }
    public string FileType { get; set; } // 'Image' or 'Document'
    public string MimeType { get; set; }
    public string FileExtension { get; set; }
    public string FileUrl { get; set; } // API endpoint: /api/File/{ChatFileId}
    public string ThumbnailUrl { get; set; } // API endpoint: /api/File/{ChatFileId}/thumbnail
    public bool HasThumbnail { get; set; }
}

// Updated ChatMessage to match your existing structure
public class ChatMessage
{
    public ulong ChatMessageId { get; set; }
    public ulong ChatRoomId { get; set; }
    public ulong SenderAppUserId { get; set; }
    public string MessageContent { get; set; }
    public string MessageType { get; set; } // 'Text', 'File', 'Image'
    public string FileUrl { get; set; } // API endpoint stored here
    public string FileName { get; set; } // Original filename
    public long? FileSize { get; set; } // File size in bytes
    public DateTime SentDate { get; set; }
    public bool IsDelivered { get; set; }
    public bool IsRead { get; set; }
    // ... other existing fields
}
```

#### 1.3 Database File Storage Service
```csharp
public interface IFileStorageService
{
    Task<long> SaveFileAsync(IFormFile file, ulong chatMessageId);
    Task<byte[]> GetFileDataAsync(long chatFileId);
    Task<byte[]> GetThumbnailDataAsync(long chatFileId);
    Task<bool> DeleteFileAsync(long chatFileId);
    Task<byte[]> GenerateThumbnailAsync(byte[] imageData);
}

public class DatabaseFileStorageService : IFileStorageService
{
    private readonly IChatRepository _chatRepository;
    private readonly ILogger<DatabaseFileStorageService> _logger;

    public DatabaseFileStorageService(
        IChatRepository chatRepository, 
        ILogger<DatabaseFileStorageService> logger)
    {
        _chatRepository = chatRepository;
        _logger = logger;
    }

    public async Task<long> SaveFileAsync(IFormFile file, ulong chatMessageId)
    {
        // Convert file to byte array
        using var memoryStream = new MemoryStream();
        await file.CopyToAsync(memoryStream);
        var fileData = memoryStream.ToArray();
        
        // Generate thumbnail for images
        byte[] thumbnailData = null;
        var fileType = GetFileType(file.ContentType);
        if (fileType == "Image")
        {
            thumbnailData = await GenerateThumbnailAsync(fileData);
        }
        
        // Save to database
        var chatFile = new ChatFile
        {
            ChatMessageId = chatMessageId,
            OriginalFileName = file.FileName,
            FileSize = file.Length,
            FileType = fileType,
            MimeType = file.ContentType,
            FileExtension = Path.GetExtension(file.FileName),
            FileData = fileData,
            ThumbnailData = thumbnailData,
            UploadedDate = DateTime.UtcNow,
            IsActive = true
        };
        
        return await _chatRepository.SaveChatFileAsync(chatFile);
    }
    
    private string GetFileType(string mimeType)
    {
        return mimeType.StartsWith("image/") ? "Image" : "Document";
    }
}
```

### Phase 2: Frontend Components (Week 2)

#### 2.1 File Upload Component
```typescript
@Component({
  selector: 'app-file-upload',
  template: `
    <div class="file-upload-area">
      <input #fileInput type="file" 
             [accept]="acceptedFileTypes" 
             (change)="onFileSelected($event)"
             multiple="false" hidden>
      
      <div class="upload-buttons">
        <button (click)="fileInput.click()" class="btn btn-outline-primary">
          <i class="fas fa-paperclip"></i> Attach File
        </button>
        <button (click)="openCamera()" class="btn btn-outline-secondary">
          <i class="fas fa-camera"></i> Camera
        </button>
      </div>
      
      <!-- Upload Progress -->
      <div *ngIf="uploadProgress > 0" class="upload-progress">
        <div class="progress">
          <div class="progress-bar" [style.width.%]="uploadProgress"></div>
        </div>
        <span>{{ uploadProgress }}% uploaded</span>
      </div>
    </div>
  `
})
export class FileUploadComponent {
  @Output() fileUploaded = new EventEmitter<FileMetadata>();
  
  acceptedFileTypes = '.jpg,.jpeg,.png,.gif,.pdf,.doc,.docx,.txt';
  uploadProgress = 0;
  
  async onFileSelected(event: Event) {
    const file = (event.target as HTMLInputElement).files?.[0];
    if (file) {
      await this.uploadFile(file);
    }
  }
  
  async uploadFile(file: File) {
    // Implementation details
  }
}
```

#### 2.2 File Message Component
```typescript
@Component({
  selector: 'app-file-message',
  template: `
    <div class="file-message" [ngClass]="{'own-message': message.isOwnMessage}">
      <!-- Image Preview -->
      <div *ngIf="isImage" class="image-preview">
        <img [src]="fileInfo.thumbnailUrl || fileInfo.fileUrl" 
             [alt]="fileInfo.originalFileName"
             (click)="openImageModal()"
             class="chat-image">
      </div>
      
      <!-- Document Preview -->
      <div *ngIf="!isImage" class="document-preview">
        <div class="document-icon">
          <i [class]="getDocumentIcon()"></i>
        </div>
        <div class="document-info">
          <span class="filename">{{ fileInfo.originalFileName }}</span>
          <span class="filesize">{{ formatFileSize(fileInfo.fileSize) }}</span>
        </div>
        <button (click)="downloadFile()" class="btn btn-sm btn-primary">
          <i class="fas fa-download"></i> Download
        </button>
      </div>
      
      <!-- Message Text (optional) -->
      <div *ngIf="message.messageContent" class="message-text">
        {{ message.messageContent }}
      </div>
      
      <div class="message-time">
        {{ message.sentDate | date:'short' }}
      </div>
    </div>
  `
})
export class FileMessageComponent {
  @Input() message: ChatMessage;
  @Input() fileInfo: FileMetadata;
  
  get isImage(): boolean {
    return this.fileInfo.fileType === 'Image';
  }
}
```

### Phase 3: Integration with Existing Chat (Week 3)

#### 3.1 Update SendMessageRequest Interface
```typescript
export interface SendMessageRequest {
  chatRoomId: number;
  senderAppUserId?: number;
  recipientAppUserId?: number;
  messageContent: string;
  messageType?: string; // 'Text', 'File', 'Image'
  fileMetadata?: FileMetadata; // New field for file attachments
  requestingUserId?: number;
  userTimeZone?: string;
}
```

#### 3.2 Update ChatMessage Interface
```typescript
export interface ChatMessage {
  // ... existing fields
  messageType: 'Text' | 'File' | 'Image' | 'System';
  hasAttachment: boolean;
  attachmentCount: number;
  fileMetadata?: FileMetadata; // File information if message contains attachment
}
```

#### 3.3 Integration in Consultant/Client Messaging Components

**Consultant Messaging Template Update:**
```html
<!-- Existing message input area -->
<div class="message-input-area">
  <div class="input-group">
    <!-- File Upload Component -->
    <app-file-upload 
      (fileUploaded)="onFileUploaded($event)"
      class="file-upload-container">
    </app-file-upload>
    
    <!-- Existing textarea -->
    <textarea 
      [(ngModel)]="newMessageText"
      placeholder="Type your message to {{ selectedConversation.otherPartyName }}..."
      class="form-control message-input"
      rows="2"
      maxlength="1000"
      (keydown)="onKeyDown($event)"
      [disabled]="isSending"
      #messageInput></textarea>
      
    <button 
      class="btn btn-primary send-button" 
      (click)="sendMessage()"
      [disabled]="(!newMessageText.trim() && !pendingFile) || isSending">
      <i class="fas fa-paper-plane" *ngIf="!isSending"></i>
      <i class="fas fa-spinner fa-spin" *ngIf="isSending"></i>
    </button>
  </div>
</div>
```

**Component Logic Update:**
```typescript
export class ConsultantMessagingComponent {
  pendingFile: FileMetadata | null = null;
  
  onFileUploaded(fileMetadata: FileMetadata) {
    this.pendingFile = fileMetadata;
    // Auto-send file message or wait for user to add text
    if (!this.newMessageText.trim()) {
      this.sendMessage(); // Send immediately if no text
    }
  }
  
  async sendMessage(): Promise<void> {
    if (!this.selectedConversation || 
        (!this.newMessageText.trim() && !this.pendingFile) || 
        this.isSending) {
      return;
    }

    const messageContent = this.newMessageText.trim();
    const fileToSend = this.pendingFile;
    
    // Clear input
    this.newMessageText = '';
    this.pendingFile = null;
    this.isSending = true;

    try {
      const request: SendMessageRequest = {
        chatRoomId: this.selectedConversation.chatRoomId,
        senderAppUserId: this.currentUserId,
        recipientAppUserId: this.selectedConversation.otherPartyUserId,
        messageContent: messageContent,
        messageType: fileToSend ? (fileToSend.fileType === 'Image' ? 'Image' : 'File') : 'Text',
        fileMetadata: fileToSend,
        requestingUserId: this.currentUserId,
        userTimeZone: this.getUserTimeZone()
      };

      const response = await this.chatService.sendMessage(request);
      // Handle response...
    } catch (error) {
      // Handle error...
    } finally {
      this.isSending = false;
    }
  }
}
```

## � **Database Storage Configuration**

### appsettings.json Configuration
```json
{
  "FileStorage": {
    "MaxFileSize": 1048576,
    "AllowedImageTypes": [".jpg", ".jpeg", ".png", ".gif", ".webp", ".bmp"],
    "AllowedDocumentTypes": [".pdf", ".txt", ".rtf"],
    "ThumbnailSize": 200,
    "BaseUrl": "https://yourdomain.com",
    "EnableImageCompression": true,
    "ImageCompressionQuality": 85
  }
}
```

### Database Storage Benefits
```sql
-- Files stored directly in database (MySQL)
tbl_chatfile:
├── FileData (longblob)           -- Original file binary data (up to 4GB)
├── ThumbnailData (longblob)      -- Thumbnail binary data (for images)
├── Metadata (filename, size, type)
└── Relationships (ChatMessageId)

-- Integration with existing tbl_chatmessage:
├── MessageType ('Text', 'File', 'Image')
├── FileUrl (API endpoint: /api/File/{ChatFileId})
├── FileName (original filename)
└── FileSize (file size in bytes)

-- Advantages:
✅ Transactional consistency
✅ Automatic backup with database
✅ Simple deployment (no file system dependencies)
✅ ACID compliance
✅ Works with existing message structure
```

### Why Keep `tbl_chatfile` Table for Database Storage?

**Critical Benefits for Database Storage:**
1. **Performance Isolation**: Keep large binary data separate from frequently queried message text
2. **Query Optimization**: Load metadata without binary data for message lists
3. **Memory Management**: Prevent loading large varbinary data unnecessarily
4. **Indexing Efficiency**: Smaller message table = faster queries
5. **Storage Management**: Easy to identify and manage large binary data
6. **Backup Optimization**: Can backup file data separately if needed

**Database Storage Approach:**
```sql
-- GOOD: Separate file data (recommended)
SELECT MessageId, MessageContent, HasAttachment 
FROM tbl_chatmessage 
WHERE ChatRoomId = @roomId; -- Fast query, no binary data

-- Load file data only when needed
SELECT FileData, ThumbnailData 
FROM tbl_chatfile 
WHERE ChatFileId = @fileId; -- On-demand file access

-- BAD: Storing in message table would cause:
-- Slower message queries, memory bloat, index fragmentation
```

**Database Size Management:**
- **1MB limit per file** keeps database size manageable
- **Automatic cleanup** of inactive files
- **Compression** on varbinary columns
- **Monitoring** of database growth

## �🔒 Security Implementation

### File Validation
```csharp
public class FileValidationService
{
    private readonly string[] _allowedImageTypes = { ".jpg", ".jpeg", ".png", ".gif", ".webp", ".bmp" };
    private readonly string[] _allowedDocumentTypes = { ".pdf", ".txt", ".rtf" }; // Limited for database storage
    private const long MaxFileSize = 1 * 1024 * 1024; // 1MB for database storage

    public ValidationResult ValidateFile(IFormFile file)
    {
        // Check file size (strict 1MB limit for database storage)
        if (file.Length > MaxFileSize)
            return ValidationResult.Error("File size exceeds 1MB limit");
            
        if (file.Length == 0)
            return ValidationResult.Error("File is empty");

        // Check file extension
        var extension = Path.GetExtension(file.FileName).ToLowerInvariant();
        if (!_allowedImageTypes.Contains(extension) && !_allowedDocumentTypes.Contains(extension))
            return ValidationResult.Error("File type not supported");

        // Check MIME type matches extension
        if (!IsValidMimeType(file.ContentType, extension))
            return ValidationResult.Error("Invalid file format");
            
        // Additional security: Check file headers (magic numbers)
        if (!IsValidFileHeader(file))
            return ValidationResult.Error("File appears to be corrupted or malicious");

        return ValidationResult.Success();
    }
    
    private bool IsValidFileHeader(IFormFile file)
    {
        // Check magic numbers to prevent file type spoofing
        using var stream = file.OpenReadStream();
        var buffer = new byte[8];
        stream.Read(buffer, 0, 8);
        stream.Position = 0;
        
        var extension = Path.GetExtension(file.FileName).ToLowerInvariant();
        return extension switch
        {
            ".jpg" or ".jpeg" => buffer[0] == 0xFF && buffer[1] == 0xD8,
            ".png" => buffer[0] == 0x89 && buffer[1] == 0x50 && buffer[2] == 0x4E && buffer[3] == 0x47,
            ".gif" => (buffer[0] == 0x47 && buffer[1] == 0x49 && buffer[2] == 0x46),
            ".pdf" => buffer[0] == 0x25 && buffer[1] == 0x50 && buffer[2] == 0x44 && buffer[3] == 0x46,
            _ => true // Allow other types to pass basic validation
        };
    }
}
```

### Access Control
```csharp
public class FileAccessService
{
    public async Task<bool> CanUserAccessFileAsync(ulong userId, string fileId)
    {
        // Check if user is participant in the chat room where file was shared
        var file = await _fileRepository.GetFileByIdAsync(fileId);
        if (file == null) return false;

        var message = await _chatRepository.GetMessageByIdAsync(file.ChatMessageId);
        if (message == null) return false;

        var chatRoom = await _chatRepository.GetChatRoomByIdAsync(message.ChatRoomId);
        if (chatRoom == null) return false;

        return chatRoom.ClientAppUserId == userId || chatRoom.ConsultantAppUserId == userId;
    }
}
```

## 📱 Mobile Considerations

### Camera Integration
```typescript
export class CameraService {
  async captureImage(): Promise<File> {
    // Use device camera API
    const stream = await navigator.mediaDevices.getUserMedia({ video: true });
    // Capture image from stream
    // Return as File object
  }
  
  async selectFromGallery(): Promise<File> {
    // Use file input with camera source
    // Return selected file
  }
}
```

## 🚀 Performance Optimizations

### Database Storage Optimizations
- **Thumbnail Generation**: Automatic 200x200px thumbnails stored as binary data
- **Image Compression**: Compress images before storing in database
- **Base64 Caching**: Cache Base64 encoded images on client side
- **Lazy Loading**: Load file data only when requested
- **Separate Queries**: Fetch metadata first, file data on demand

### Caching Strategy
```csharp
// Metadata-first approach
var messages = await GetChatMessagesAsync(roomId); // No file data
var fileMetadata = messages.Where(m => m.HasAttachment).Select(m => m.FileMetadata);

// Load file data only when needed
var fileData = await GetFileDataAsync(fileId); // On-demand loading
```

### Database Performance
- **Separate File Queries**: Don't load binary data in message lists
- **Indexed Lookups**: Fast file retrieval by ChatFileId
- **Compression**: Use SQL Server compression on varbinary columns
- **Connection Pooling**: Efficient database connections

## 📊 Monitoring & Analytics

### Metrics to Track
- File upload success/failure rates
- Average upload time by file size/type
- Storage usage per user/chat room
- Popular file types and sizes
- Download/view statistics

### Logging
```csharp
// File operation logging
_logger.LogInformation("File upload started: {FileName} ({FileSize} bytes) by user {UserId}", 
    fileName, fileSize, userId);
_logger.LogInformation("File upload completed: {FileId} in {Duration}ms", 
    fileId, duration);
```

## 🧪 Testing Strategy

### Unit Tests
- File validation logic
- File upload/download services
- Security access control
- Thumbnail generation

### Integration Tests
- End-to-end file sharing workflow
- Real-time notification delivery
- File access permissions
- Error handling scenarios

### Performance Tests
- Large file upload handling
- Concurrent upload scenarios
- Storage quota enforcement
- CDN response times

## 📋 Implementation Checklist

### Backend Tasks
- [ ] Create `tbl_chatfile` table
- [ ] Update `tbl_chatmessage` schema
- [ ] Implement `FileController` with upload/download endpoints
- [ ] Create `BlobStorageService` for Azure integration
- [ ] Add file validation and security services
- [ ] Update `ChatService` to handle file messages
- [ ] Implement thumbnail generation
- [ ] Add virus scanning integration
- [ ] Create file access control middleware
- [ ] Update SignalR notifications for file messages

### Frontend Tasks
- [ ] Create `FileUploadComponent`
- [ ] Create `FileMessageComponent`
- [ ] Update `SendMessageRequest` interface
- [ ] Update `ChatMessage` interface
- [ ] Integrate file upload in consultant messaging
- [ ] Integrate file upload in client messaging
- [ ] Add file preview modal
- [ ] Implement download functionality
- [ ] Add upload progress indicators
- [ ] Add camera capture support
- [ ] Update message display logic
- [ ] Add file type icons and formatting

### Testing Tasks
- [ ] Unit test file validation
- [ ] Integration test file upload flow
- [ ] Test real-time file notifications
- [ ] Performance test large file handling
- [ ] Security test access controls
- [ ] Mobile testing on various devices
- [ ] Cross-browser compatibility testing

### Deployment Tasks
- [ ] Configure Azure Blob Storage
- [ ] Set up CDN endpoints
- [ ] Configure virus scanning service
- [ ] Update database schema
- [ ] Deploy backend changes
- [ ] Deploy frontend changes
- [ ] Monitor initial rollout
- [ ] Performance monitoring setup

## 🎯 Success Criteria

- ✅ Users can upload images and documents up to 1MB
- ✅ Files are securely stored in database with access control
- ✅ Real-time notifications work for file messages
- ✅ Upload time < 3 seconds for files under 1MB
- ✅ Thumbnail generation < 1 second for images
- ✅ 99.9% file upload success rate
- ✅ Zero security vulnerabilities in file handling
- ✅ Database size remains manageable (< 100MB growth per month)
- ✅ Message list queries remain fast (< 200ms)
- ✅ File sharing works in both consultant and client interfaces
- ✅ Transactional consistency maintained across message/file operations

---

*Document Status: Ready for Implementation*  
*Next Step: Phase 1 Backend Infrastructure*  
*Estimated Timeline: 3 weeks*  
*Priority: High*