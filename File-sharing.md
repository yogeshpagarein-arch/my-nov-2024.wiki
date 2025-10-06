-- File Sharing Database Schema - MySQL Version
-- OneOOne Chat Application
-- Created: October 6, 2025

-- Create the chat file table for storing file attachments
CREATE TABLE tbl_chatfile (
    ChatFileId bigint AUTO_INCREMENT PRIMARY KEY,
    ChatMessageId bigint NOT NULL,
    OriginalFileName varchar(255) NOT NULL,
    FileSize bigint NOT NULL,
    FileType varchar(10) NOT NULL COMMENT 'Image or Document',
    MimeType varchar(100) NOT NULL,
    FileExtension varchar(10) NOT NULL,
    FileData longblob NOT NULL COMMENT 'Binary file data (< 1MB)',
    ThumbnailData longblob COMMENT 'Thumbnail binary data (for images)',
    UploadedDate timestamp DEFAULT CURRENT_TIMESTAMP,
    IsActive tinyint(1) DEFAULT 1,
    
    CONSTRAINT FK_ChatFile_ChatMessage 
        FOREIGN KEY (ChatMessageId) REFERENCES tbl_chatmessage(ChatMessageId)
        ON DELETE CASCADE,
    
    -- Ensure file size limit (1MB = 1048576 bytes)
    CONSTRAINT CK_ChatFile_FileSize CHECK (FileSize <= 1048576)
);

-- Create indexes for performance
CREATE INDEX IX_ChatFile_ChatMessageId ON tbl_chatfile(ChatMessageId);
CREATE INDEX IX_ChatFile_FileType ON tbl_chatfile(FileType);
CREATE INDEX IX_ChatFile_UploadedDate ON tbl_chatfile(UploadedDate);
CREATE INDEX IX_ChatFile_IsActive ON tbl_chatfile(IsActive);

-- Add columns to existing chat message table
ALTER TABLE tbl_chatmessage 
ADD COLUMN HasAttachment tinyint(1) DEFAULT 0,
ADD COLUMN AttachmentCount int DEFAULT 0;

-- Create index on new attachment column
CREATE INDEX IX_ChatMessage_HasAttachment ON tbl_chatmessage(HasAttachment);

-- Verify the table was created successfully
DESCRIBE tbl_chatfile;

-- Show the updated chat message table structure
DESCRIBE tbl_chatmessage;