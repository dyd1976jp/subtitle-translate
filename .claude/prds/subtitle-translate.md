---
name: subtitle-translate
description: Python CLI tool for video subtitle extraction, correction, and translation using Whisper and local LLMs
status: backlog
created: 2025-09-06T09:39:55Z
---

# PRD: subtitle-translate

## Executive Summary

subtitle-translate is a modular Python command-line tool designed to extract, process, and translate video subtitles. It leverages OpenAI Whisper for speech recognition and local LLMs (via LM Studio/Ollama) for intelligent subtitle correction and translation. The tool emphasizes modularity, allowing each component to function independently while maintaining seamless integration for end-to-end subtitle processing workflows.

## Problem Statement

### What problem are we solving?
Content creators and localization teams face significant challenges in making video content accessible across language barriers:
- Manual subtitle creation is time-consuming and expensive
- Existing automated tools often produce inaccurate transcriptions with speech recognition errors
- Translation services lack context awareness and domain-specific terminology handling
- Current solutions don't provide flexible, modular workflows for different use cases

### Why is this important now?
- Explosive growth in video content requiring multi-language accessibility
- Increasing demand for rapid content localization
- Rise of powerful local LLMs enabling high-quality, privacy-preserving translation
- Need for cost-effective alternatives to manual subtitle services

## User Stories

### Primary User Personas

**1. Content Creator (Individual)**
- *As a* content creator producing educational videos
- *I want to* automatically generate accurate subtitles in multiple languages
- *So that* my content reaches a global audience without manual transcription costs

**2. Localization Team Member**
- *As a* localization specialist
- *I want to* quickly generate base translations with proper terminology
- *So that* I can focus on cultural adaptation rather than initial translation

**3. Technical Documentation Team**
- *As a* technical writer working with video tutorials
- *I want to* ensure technical terms are consistently translated
- *So that* documentation maintains accuracy across languages

### Detailed User Journeys

**Journey 1: Full Pipeline Processing**
1. User has MP4 video file with English speech
2. Runs extraction module → generates audio file
3. Runs transcription → creates English SRT with potential errors
4. Runs correction → fixes speech recognition errors
5. Runs summarization → extracts key terms and context
6. Runs translation → produces bilingual Chinese-English subtitles
7. Reviews output and adjusts terminology dictionary if needed

**Journey 2: Translation-Only Workflow**
1. User has existing SRT file from another source
2. Adds custom terminology to project dictionary
3. Runs summarization for context extraction
4. Runs translation with terminology enforcement
5. Receives properly formatted bilingual output

## Requirements

### Functional Requirements

**Core Modules**

**1. Audio Extraction Module**
- Extract audio from MP4 video files
- Support common video formats (MP4, MKV, AVI)
- Preserve audio quality for optimal recognition
- Output: WAV/MP3 files in `output/audio/` directory

**2. Speech Recognition Module**
- Integrate OpenAI Whisper (large model)
- Generate timestamped transcriptions
- Support language auto-detection
- Handle long-form content (>1 hour)
- Output: SRT files in `output/transcripts/` directory

**3. Summarization & Terminology Extraction Module**
- Multi-round summarization for context understanding
- Automatic technical term extraction
- Key phrase identification
- Generate context documents for translation reference
- Output: JSON/TXT files in `output/summaries/` directory

**4. Subtitle Correction Module**
- Remove filler words (ah, um, 那个)
- Fix common homophone errors (Chinese/Japanese)
- Correct punctuation and capitalization
- Maintain timestamp accuracy
- Output: Corrected SRT in `output/corrected/` directory

**5. Translation Module**
- Integrate with LM Studio (primary) and Ollama
- Support for future OpenAI API integration
- Context-aware translation using summaries
- Terminology dictionary enforcement (project + global)
- Multi-language support (Chinese, Japanese, English initially)
- Output: Bilingual SRT in `output/translated/` directory

**Supporting Features**

**6. Configuration Management**
- TOML configuration format
- Multiple profile support
- Per-project settings override
- Global defaults

**7. Terminology Management**
- JSON format dictionaries
- Project-level and global dictionaries
- Dictionary hierarchy (project overrides global)
- Import/export functionality

**8. Batch Processing**
- Process entire directories
- Maintain folder structure in output
- Resume capability for interrupted jobs

**9. CLI Interface**
- Independent module commands:
  - `subtitle-extract <video_file>`
  - `subtitle-transcribe <audio_file>`
  - `subtitle-summarize <subtitle_file>`
  - `subtitle-correct <subtitle_file>`
  - `subtitle-translate <subtitle_file>`
- Common flags for all modules
- Configuration file specification

### Non-Functional Requirements

**Performance**
- Process 1-hour video in under 30 minutes (with GPU)
- Support videos up to 4 hours in length
- Memory-efficient streaming for large files
- Parallel processing for batch operations

**Reliability**
- Automatic retry mechanism (3 attempts) for LLM calls
- Graceful degradation when services unavailable
- Checkpoint saving for long operations
- Comprehensive error logging

**Usability**
- Clear progress indicators (progress bar + logs)
- Intuitive error messages with resolution steps
- Detailed help documentation for each module
- Example workflows in documentation

**Compatibility**
- Python 3.8+ support
- macOS (development) and Ubuntu (production) compatibility
- Docker container option for consistent deployment
- Virtual environment support

**Extensibility**
- Plugin architecture for new LLM providers
- Modular design for easy feature additions
- Well-documented APIs between modules
- Standard input/output formats

## Success Criteria

### Measurable Outcomes
- **Accuracy**: >95% word accuracy for speech recognition (clear audio)
- **Translation Quality**: >85% accuracy compared to professional translation
- **Performance**: <30 minutes processing time for 1-hour video
- **Reliability**: <1% failure rate after retries
- **Adoption**: 100+ active users within 3 months

### Key Metrics and KPIs
- Average processing time per video minute
- Translation accuracy score (BLEU/human evaluation)
- Terminology consistency rate
- User retention rate (weekly active users)
- Module usage distribution
- Error rate by module

## Constraints & Assumptions

### Technical Constraints
- Whisper large model requires ~10GB VRAM
- LM Studio must be running locally
- Internet required for initial Whisper model download
- Processing speed limited by GPU availability

### Assumptions
- Users have basic command-line familiarity
- Local LLM services are properly configured
- Input videos have reasonable audio quality
- Users can provide terminology dictionaries for specialized content

### Resource Limitations
- Single developer/small team maintenance
- Limited testing resources for all language pairs
- Community-driven documentation and examples

## Out of Scope

**Explicitly NOT building:**
- GUI/Web interface (CLI only)
- Real-time/streaming subtitle generation
- Video editing capabilities
- Subtitle burning/hardcoding into video
- Speech synthesis/dubbing features
- Collaborative editing features
- Cloud hosting service
- Mobile application
- Direct video platform integrations (YouTube, etc.)
- Paid translation API integrations (in initial version)
- Subtitle styling/formatting beyond basic SRT

## Dependencies

### External Dependencies
- **OpenAI Whisper**: Speech recognition engine
- **FFmpeg**: Audio extraction from video
- **LM Studio/Ollama**: Local LLM inference
- **Python Libraries**:
  - whisper (OpenAI)
  - ffmpeg-python
  - requests (API calls)
  - rich (progress bars)
  - toml (configuration)
  - pysrt or similar (subtitle parsing)

### Internal Dependencies
- Each module depends on standardized output formats
- Translation module requires summarization output for context
- Correction module requires transcription output

### Development Dependencies
- Python 3.8+ environment
- CUDA toolkit (for GPU acceleration)
- Git for version control
- pytest for testing framework

## Technical Architecture Overview

### Module Structure
```
subtitle-translate/
├── subtitle_extract/       # Audio extraction module
├── subtitle_transcribe/    # Whisper integration
├── subtitle_summarize/     # Context extraction
├── subtitle_correct/       # Error correction
├── subtitle_translate/     # Translation engine
├── common/                 # Shared utilities
│   ├── config.py          # Configuration management
│   ├── dictionary.py      # Terminology handling
│   └── io_utils.py        # File I/O helpers
├── configs/               # Configuration files
└── dictionaries/          # Terminology dictionaries
```

### Data Flow
1. Video → Audio Extraction → Audio File
2. Audio → Whisper → Raw Transcript
3. Raw Transcript → Correction → Clean Transcript
4. Clean Transcript → Summarization → Context + Terms
5. Clean Transcript + Context → Translation → Bilingual Subtitle

## Risk Mitigation

### Technical Risks
- **Risk**: Whisper model download failures
  - **Mitigation**: Provide manual installation guide, offline model loading

- **Risk**: LLM service unavailability
  - **Mitigation**: Clear service status checking, queue management

- **Risk**: Memory overflow with large videos
  - **Mitigation**: Chunked processing, streaming architecture

### User Adoption Risks
- **Risk**: Complex setup process
  - **Mitigation**: Detailed setup guides, Docker option, setup validation script

- **Risk**: Poor translation quality
  - **Mitigation**: Terminology dictionaries, human-in-the-loop options

## Future Enhancements

### Phase 2 Considerations
- OpenAI API integration option
- Additional language support
- GUI wrapper for non-technical users
- Cloud processing option
- Collaborative terminology management
- Quality scoring and automatic validation
- Integration with popular video platforms
- Real-time processing capabilities

## Implementation Recommendations

### Development Priorities
1. Core pipeline modules (extract → transcribe → translate)
2. Configuration and dictionary management
3. Correction and summarization modules
4. Batch processing capabilities
5. Advanced error handling and retries

### Testing Strategy
- Unit tests for each module
- Integration tests for full pipeline
- Performance benchmarks
- Language-specific test suites
- User acceptance testing with real content

## Appendix

### Sample Configuration (TOML)
```toml
[general]
output_dir = "./output"
log_level = "INFO"
language_pair = "en-zh"

[whisper]
model_size = "large"
device = "cuda"
language = "auto"

[llm]
provider = "lm_studio"
endpoint = "http://localhost:1234/v1"
model = "qwen2.5-7b"
temperature = 0.3

[translation]
preserve_terminology = true
dictionary_path = "./dictionaries/project.json"
max_length_ratio = 1.5
```

### Sample Terminology Dictionary (JSON)
```json
{
  "global": {
    "API": "API接口",
    "Docker": "Docker容器",
    "Kubernetes": "Kubernetes"
  },
  "project": {
    "specific_term": "特定术语"
  }
}
```