# iDownload - Project Overview

## Description

**iDownload** is a CLI-based download manager for HTTP and FTP file URLs written in Java with Spring Boot. The application supports multi-connection downloads for faster file transfers and intelligent connection management.

## Core Features

- **Multi-protocol support**: Downloads files via HTTP and FTP protocols
- **Multi-connection downloads**: Splits large files into chunks and downloads them in parallel for improved speeds
- **Intelligent connection management**: Automatically determines the optimal number of connections based on file size
- **Progress tracking**: Real-time download progress with speed indicators
- **Resume capability**: Supports partial downloads for HTTP servers that accept range requests
- **Automatic file merging**: Combines partial downloads into a single complete file

## Architecture

### Main Components

1. **DownloaderApplication.java** - Spring Boot entry point with CLI runner
2. **DownloaderService** - Service interface and implementation for handling downloads
3. **Downloader.java** - Core download orchestrator (115 lines)
4. **PartialDownloader.java** - Handles individual download chunks in separate threads (41 lines)

### Protocol Abstraction

- **Connection** interface - Common contract for HTTP/FTP protocols
- **HttpConnection** - HTTP implementation with range request support
- **FtpConnection** - FTP implementation
- **ConnectionFactory** - Factory pattern for creating protocol-specific connections

### Supporting Components

- **ArgsDataParseDTO** - Data transfer object for command-line arguments
- **DownloaderUtil** - Utility methods for file operations
- **CallbackByteChannel** - Custom byte channel with progress callback support
- **ProgressCallBack** - Interface for progress update notifications

## Technical Details

- **Total codebase**: ~776 lines of Java code
- **Test coverage**: ~174 lines of test code (3 test classes)
- **Java version**: 1.8
- **Spring Boot version**: 2.1.3.RELEASE

### Dependencies

- **Spring Boot Starter** - Application framework
- **Apache HttpClient 4.5.7** - HTTP protocol support
- **Apache Commons Net 3.6** - FTP protocol support
- **Apache Commons IO 2.6** - File utilities
- **Apache Commons CLI 1.4** - Command-line argument parsing
- **progressbar 0.7.2** - CLI progress visualization
- **PowerMock 2.0.0** - Unit testing framework
- **MockServer 5.5.1** - HTTP server mocking for tests

## Intelligent Connection Logic

The system automatically decides the number of parallel connections based on file size:

| File Size Range | Number of Connections |
|----------------|----------------------|
| < 4 MB | 1 connection |
| 4-10 MB | 2 connections |
| 10-80 MB | 4 connections |
| 80-200 MB | 8 connections |
| > 200 MB | 12 connections |

Users can override this automatic selection with the `--con` parameter.

## Build & Run

### Compile

```bash
./gradlew bootjar
```

### Run Commands

**HTTP Download:**
```bash
java -jar build/libs/iDownload-0.0.1.jar --url <url> --path <path>
```

**HTTP with Custom Connections:**
```bash
java -jar build/libs/iDownload-0.0.1.jar --url <url> --path <path> --con <number_of_connections>
```

**FTP Download:**
```bash
java -jar build/libs/iDownload-0.0.1.jar --url <url> --path <path> --user <username> --pass <password>
```

**Help Menu:**
```bash
java -jar build/libs/iDownload-0.0.1.jar --help
```

### Command-Line Options

| Option | Required | Description |
|--------|----------|-------------|
| `--url` | Yes | URL of the file to download |
| `--path` | Yes | Local path where file will be saved |
| `--user` | No | Username for FTP authentication |
| `--pass` | No | Password for FTP authentication |
| `--con` | No | Number of connections (overrides automatic detection) |
| `--help` | No | Display help menu |

## Testing

### Run Unit Tests

```bash
./gradlew test
```

### Test Report Location

Test reports are generated at:
```
/build/reports/tests/test/packages/com.example.idownload.html
```

### Test Classes

1. **DownloaderServiceTest.java** - Tests for download service
2. **DownloadUtilTest.java** - Tests for utility methods
3. **ConnectionFactoryTest.java** - Tests for connection factory

## Project Structure

```
iDownload/
├── src/
│   ├── main/
│   │   ├── java/com/example/idownload/
│   │   │   ├── DownloaderApplication.java
│   │   │   ├── Downloader.java
│   │   │   ├── PartialDownloader.java
│   │   │   ├── ProgressCallBack.java
│   │   │   ├── CallbackByteChannel.java
│   │   │   ├── dto/
│   │   │   │   └── ArgsDataParseDTO.java
│   │   │   ├── protocols/
│   │   │   │   ├── Connection.java
│   │   │   │   ├── ConnectionFactory.java
│   │   │   │   ├── HttpConnection.java
│   │   │   │   └── FtpConnection.java
│   │   │   ├── service/
│   │   │   │   ├── DownloaderService.java
│   │   │   │   └── DownloaderServiceImpl.java
│   │   │   └── Utils/
│   │   │       └── DownloaderUtil.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/com/example/idownload/
│           ├── DownloaderServiceTest.java
│           ├── DownloadUtilTest.java
│           └── ConnectionFactoryTest.java
├── documentation/
│   └── iDownloadDemo.mp4
├── build.gradle
├── settings.gradle
├── gradlew
├── gradlew.bat
└── README.md
```

## How It Works

1. **Initialization**: User provides URL and local path via command-line arguments
2. **Connection Setup**: Factory creates appropriate connection type (HTTP/FTP)
3. **Metadata Retrieval**: System checks file size and range support
4. **Connection Calculation**: Determines optimal number of parallel connections
5. **Chunking**: Divides file into portions based on connection count
6. **Parallel Download**: Each connection downloads its assigned chunk to a temporary file
7. **Progress Tracking**: Real-time updates via progress bar with speed metrics
8. **Merging**: Combines all partial files into final output file
9. **Cleanup**: Deletes temporary partial files

## Key Implementation Details

### Multi-threaded Downloads

Each file chunk is downloaded in a separate thread using `PartialDownloader`:
- Uses Java NIO `ReadableByteChannel` for efficient I/O
- Implements `CountDownLatch` for thread synchronization
- Transfers data directly to `FileOutputStream` channels

### HTTP Range Requests

For HTTP downloads:
- Checks `Accept-Ranges` header to verify server support
- Uses `Range: bytes=start-end` headers for partial content requests
- Falls back to single-connection download if ranges not supported

### FTP Implementation

For FTP downloads:
- Single connection only (no multi-connection support)
- Uses Apache Commons Net `FTPClient`
- Supports authentication with username/password
- Binary file transfer mode

## Documentation

A demo video (`iDownloadDemo.mp4`) is included in the `documentation/` folder showing the tool in action.

## Summary

iDownload is a well-structured download manager that implements:
- ✅ Concurrent downloading for improved performance
- ✅ Protocol abstraction for extensibility
- ✅ Automatic optimization based on file size
- ✅ Clean separation of concerns with Spring Boot
- ✅ Comprehensive unit test coverage
- ✅ User-friendly CLI with progress visualization
