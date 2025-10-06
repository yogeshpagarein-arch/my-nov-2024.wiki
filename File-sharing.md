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
- **Maximum File Size**: 10MB per file
- **Supported Formats**: 
  - Images: .jpg, .jpeg, .png, .gif, .webp, .bmp
  - Documents: .pdf, .doc, .docx, .txt, .rtf, .xls, .xlsx, .ppt, .pptx
- **Storage**: Azure Blob Storage with CDN
- **Security**: Virus scanning, access control, secure URLs
- **Performance**: Thumbnail generation, lazy loading, compression

## 🏗️ Architecture Overview

### Backend Components

```
┌─────────────────────────────────────────────────────────────┐
│                    FILE SHARING ARCHITECTURE                │
└─────────────────────────────────────────────────────────────┘

┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   File Upload   │    │  Local File     │    │  File Delivery  │
│   Controller    │───▶│   System        │───▶│   Controller    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Validation    │    │  File Metadata  │    │   Access        │
│   & Security    │    │   (tbl_chatfile)│    │   Control       │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Database Schema Updates

#### New Table: `tbl_chatfile`
```sql
CREATE TABLE tbl_chatfile (
    ChatFileId bigint IDENTITY(1,1) PRIMARY KEY,
    ChatMessageId bigint NOT NULL,
    OriginalFileName nvarchar(255) NOT NULL,
    StoredFileName nvarchar(255) NOT NULL, -- GUID-based filename for security
    FileSize bigint NOT NULL,
    FileType varchar(10) NOT NULL, -- 'Image' or 'Document'
    MimeType varchar(100) NOT NULL,
    FileExtension varchar(10) NOT NULL,
    RelativeFilePath nvarchar(500) NOT NULL, -- Path relative to uploads folder
    ThumbnailPath nvarchar(500), -- Path to thumbnail (for images)
    UploadedDate datetime2 DEFAULT GETUTCDATE(),
    IsActive bit DEFAULT 1,
    
    CONSTRAINT FK_ChatFile_ChatMessage 
        FOREIGN KEY (ChatMessageId) REFERENCES tbl_chatmessage(ChatMessageId)
)

-- Indexes for performance
CREATE INDEX IX_ChatFile_ChatMessageId ON tbl_chatfile(ChatMessageId);
CREATE INDEX IX_ChatFile_FileType ON tbl_chatfile(FileType);
CREATE INDEX IX_ChatFile_UploadedDate ON tbl_chatfile(UploadedDate);
```

#### Updated Table: `tbl_chatmessage`
```sql
-- Add new columns to existing table
ALTER TABLE tbl_chatmessage ADD
    HasAttachment bit DEFAULT 0,
    AttachmentCount int DEFAULT 0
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
    public string RelativeFilePath { get; set; }
    public string FileUrl { get; set; } // Generated URL for downloads
    public string ThumbnailUrl { get; set; }
}
```

#### 1.3 Local File Storage Service
```csharp
public interface IFileStorageService
{
    Task<string> SaveFileAsync(IFormFile file, ulong chatRoomId);
    Task<Stream> GetFileStreamAsync(string relativePath);
    Task<bool> DeleteFileAsync(string relativePath);
    Task<string> GenerateThumbnailAsync(string imagePath);
    string GetFileUrl(string relativePath);
}

public class LocalFileStorageService : IFileStorageService
{
    private readonly string _uploadsBasePath;
    private readonly IConfiguration _configuration;

    public LocalFileStorageService(IConfiguration configuration)
    {
        _configuration = configuration;
        _uploadsBasePath = configuration["FileStorage:UploadsPath"] ?? "wwwroot/uploads";
        EnsureDirectoryExists(_uploadsBasePath);
    }

    public async Task<string> SaveFileAsync(IFormFile file, ulong chatRoomId)
    {
        // Create structured folder: uploads/chatrooms/{chatRoomId}/{year}/{month}/
        var now = DateTime.UtcNow;
        var folderPath = Path.Combine(_uploadsBasePath, 
            "chatrooms", 
            chatRoomId.ToString(), 
            now.Year.ToString(), 
            now.Month.ToString("00"));
        
        EnsureDirectoryExists(folderPath);
        
        // Generate unique filename: {GUID}.{extension}
        var extension = Path.GetExtension(file.FileName);
        var storedFileName = $"{Guid.NewGuid()}{extension}";
        var fullPath = Path.Combine(folderPath, storedFileName);
        
        // Save file
        using var stream = new FileStream(fullPath, FileMode.Create);
        await file.CopyToAsync(stream);
        
        // Return relative path
        return Path.GetRelativePath(_uploadsBasePath, fullPath);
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

## � **Simplified File Storage Configuration**

### appsettings.json Configuration
```json
{
  "FileStorage": {
    "UploadsPath": "wwwroot/uploads",
    "MaxFileSize": 10485760,
    "AllowedImageTypes": [".jpg", ".jpeg", ".png", ".gif", ".webp", ".bmp"],
    "AllowedDocumentTypes": [".pdf", ".doc", ".docx", ".txt", ".rtf"],
    "ThumbnailSize": 200,
    "BaseUrl": "https://yourdomain.com"
  }
}
```

### Folder Structure
```
wwwroot/
└── uploads/
    └── chatrooms/
        ├── 1001/          # ChatRoomId
        │   ├── 2025/      # Year
        │   │   ├── 01/    # Month
        │   │   │   ├── abc123.jpg
        │   │   │   └── def456.pdf
        │   │   └── 02/
        │   └── thumbnails/
        │       └── abc123_thumb.jpg
        └── 1002/
```

### Why Keep `tbl_chatfile` Table?

**Benefits of Separate File Table:**
1. **Clean Separation**: Message text vs file metadata
2. **Performance**: Don't load file data when displaying message list
3. **Scalability**: Can support multiple files per message later
4. **Indexing**: Efficient file-specific queries
5. **Audit Trail**: Track file operations independently
6. **Storage Flexibility**: Easy to move files between storage systems

**Alternative (NOT Recommended):**
```sql
-- Adding directly to tbl_chatmessage would bloat the table
ALTER TABLE tbl_chatmessage ADD
    FileName nvarchar(255),
    FileSize bigint,
    FilePath nvarchar(500),
    -- This approach doesn't scale well
```

## �🔒 Security Implementation

### File Validation
```csharp
public class FileValidationService
{
    private readonly string[] _allowedImageTypes = { ".jpg", ".jpeg", ".png", ".gif", ".webp", ".bmp" };
    private readonly string[] _allowedDocumentTypes = { ".pdf", ".doc", ".docx", ".txt", ".rtf", ".xls", ".xlsx", ".ppt", ".pptx" };
    private const long MaxFileSize = 10 * 1024 * 1024; // 10MB

    public ValidationResult ValidateFile(IFormFile file)
    {
        // Check file size
        if (file.Length > MaxFileSize)
            return ValidationResult.Error("File size exceeds 10MB limit");

        // Check file extension
        var extension = Path.GetExtension(file.FileName).ToLowerInvariant();
        if (!_allowedImageTypes.Contains(extension) && !_allowedDocumentTypes.Contains(extension))
            return ValidationResult.Error("File type not supported");

        // Check MIME type
        if (!IsValidMimeType(file.ContentType, extension))
            return ValidationResult.Error("Invalid file format");

        return ValidationResult.Success();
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

### Image Optimization
- **Thumbnail Generation**: Automatic 200x200px thumbnails for images
- **Image Compression**: Reduce file size while maintaining quality
- **Lazy Loading**: Load images only when visible in chat
- **CDN Integration**: Serve files from Azure CDN for faster delivery

### Caching Strategy
- **Browser Caching**: Cache thumbnails and small files locally
- **Service Worker**: Offline file access for recently viewed files
- **Memory Management**: Lazy unload of file previews in long chat histories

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

- ✅ Users can upload images and documents up to 10MB
- ✅ Files are securely stored and access-controlled
- ✅ Real-time notifications work for file messages
- ✅ Upload time < 5 seconds for files under 5MB
- ✅ Thumbnail generation < 2 seconds for images
- ✅ 99.9% file upload success rate
- ✅ Zero security vulnerabilities in file handling
- ✅ Mobile camera integration works seamlessly
- ✅ File sharing works in both consultant and client interfaces

---

*Document Status: Ready for Implementation*  
*Next Step: Phase 1 Backend Infrastructure*  
*Estimated Timeline: 3 weeks*  
*Priority: High*