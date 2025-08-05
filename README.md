# Video Processing Pipeline

An automated video processing pipeline that extracts metadata, checks for corruption, performs pose detection, and manages file organization.

## Overview

This project implements a comprehensive video processing automation system that:

- 📁 Monitors input folders for new video files
- 📊 Extracts video metadata (duration, resolution, codec, frame rate)
- 🔍 Checks for file corruption using FFmpeg
- 🤖 Performs pose detection using YOLOv11n
- 💾 Stores results in PostgreSQL database
- 📁 Organizes processed files automatically
- ⏰ Runs continuously with configurable intervals

## Features

- **Automated Processing**: Continuous monitoring and processing of new video files
- **Metadata Extraction**: Comprehensive video file analysis
- **Corruption Detection**: Reliable file integrity checking
- **Pose Detection**: Advanced pose detection using YOLOv11n model
- **Database Integration**: PostgreSQL storage for processing results
- **File Management**: Automatic organization of processed files
- **Configuration Driven**: Flexible YAML-based configuration
- **Robust Error Handling**: Comprehensive logging and error recovery

## Project Structure

```
video_processor/
├── main.py                    # Entry point
├── config/
│   ├── config.yaml           # Configuration settings
│   └── settings.py           # Configuration loader
├── core/
│   ├── video_processor.py    # Main processor class
│   ├── metadata_extractor.py # Metadata extraction
│   ├── database.py           # Database interface
│   ├── pose_detector.py      # Pose detection
│   └── file_manager.py       # File operations
├── tests/                    # Test suite
├── sql/                      # Database schemas
└── docs/                     # Documentation
```

## Prerequisites

- Python 3.8+
- PostgreSQL database
- FFmpeg installed on system
- Sufficient storage for video processing

## Quick Start

*Note: This project is currently under development. Full implementation and setup instructions will be available soon.*

1. Clone the repository
2. Install dependencies: \`pip install -r requirements.txt\`
3. Configure database and paths in \`config/config.yaml\`
4. Run the processor: \`python main.py\`

## Development Plan

This project is being developed in 7 structured phases:

1. **Project Setup** - Architecture and dependencies
2. **Database & Configuration** - PostgreSQL integration
3. **Metadata & Corruption Check** - FFmpeg integration
4. **Database Operations** - Data persistence
5. **Pose Detection** - YOLOv11n implementation
6. **Automation & Scheduling** - Continuous processing
7. **Testing & Documentation** - Quality assurance

## Technology Stack

- **Python 3.8+** - Main programming language
- **PostgreSQL** - Database for results storage
- **FFmpeg** - Video metadata and corruption checking
- **YOLOv11n** - Pose detection model
- **PyYAML** - Configuration management
- **OpenCV** - Video processing utilities

## License

This project is developed for educational and demonstration purposes.

## Contributing

This is a demonstration project developed as part of a technical interview process.
