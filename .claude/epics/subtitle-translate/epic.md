---
name: subtitle-translate
status: backlog
created: 2025-09-06T09:48:14Z
progress: 0%
prd: .claude/prds/subtitle-translate.md
github: [Will be updated when synced to GitHub]
---

# Epic: subtitle-translate

## Overview

Python CLI tool implementing a modular subtitle processing pipeline leveraging OpenAI Whisper for speech recognition and local LLMs for intelligent translation. The architecture prioritizes simplicity, reusability, and minimal dependencies while maintaining high accuracy through context-aware processing and terminology management.

## Architecture Decisions

### Core Technical Choices
- **Python 3.8+** with type hints for maintainability
- **Modular CLI architecture** using Click framework for clean command separation
- **Shared utilities pattern** to eliminate code duplication across modules
- **FFmpeg wrapper** instead of native video processing for broader format support
- **OpenAI Whisper** large model for best accuracy vs speed tradeoff
- **LM Studio as primary LLM** with clean abstraction for future provider additions
- **TOML configuration** for human-readable settings with schema validation
- **SRT format** as primary subtitle format (most widely supported)

### Design Patterns
- **Command pattern** for CLI modules with shared base class
- **Factory pattern** for LLM provider instantiation
- **Strategy pattern** for different translation approaches
- **Pipeline pattern** for data flow between modules
- **Repository pattern** for dictionary management

### Simplification Strategies
- Leverage existing libraries (whisper, ffmpeg-python, pysrt) instead of reimplementing
- Single configuration file with inheritance instead of complex config management
- Unified output format (SRT) to simplify inter-module communication
- Reuse correction logic in translation module to avoid duplication

## Technical Approach

### Core Components

**1. Shared Foundation (`common/`)**
- Base CLI command class with progress/logging
- Configuration loader with TOML validation
- Dictionary manager for terminology handling
- SRT parser/writer utilities
- LLM provider abstraction

**2. Processing Modules**
- `subtitle_extract`: FFmpeg wrapper for audio extraction
- `subtitle_transcribe`: Whisper integration with chunking for long videos
- `subtitle_correct`: LLM-based error correction with configurable rules
- `subtitle_summarize`: Context extraction using LLM chain-of-thought
- `subtitle_translate`: Context-aware translation with terminology enforcement

**3. Configuration System**
- Single `config.toml` with profile support
- Environment variable overrides
- Validation on startup
- Auto-migration for config updates

### Data Flow Architecture
```
Video File → [Extract] → Audio File
    ↓
Audio File → [Transcribe] → Raw SRT
    ↓
Raw SRT → [Correct] → Clean SRT
    ↓            ↓
    ↓    [Summarize] → Context JSON
    ↓            ↓
Clean SRT + Context → [Translate] → Bilingual SRT
```

### Infrastructure Considerations
- **Docker support** for consistent deployment with pre-installed dependencies
- **GPU detection** with automatic fallback to CPU
- **Batch processing** using Python multiprocessing for parallel execution
- **Progress tracking** with rich library for better UX
- **Structured logging** with levels for debugging

## Implementation Strategy

### Development Phases
1. **Phase 1: Foundation** - Common utilities, config, and basic CLI structure
2. **Phase 2: Core Pipeline** - Extract, transcribe, and translate modules
3. **Phase 3: Enhancement** - Correction and summarization modules
4. **Phase 4: Polish** - Batch processing, error handling, and documentation

### Risk Mitigation
- Start with MVP pipeline (extract → transcribe → translate) for early validation
- Implement comprehensive error handling from the start
- Add retry logic for LLM calls to handle transient failures
- Include setup validation script to catch configuration issues early

### Testing Approach
- Unit tests for each module's core logic
- Integration tests for full pipeline with sample videos
- Mock LLM responses for deterministic testing
- Performance benchmarks with different video lengths

## Task Breakdown Preview

High-level task categories (aiming for minimal complexity):

- [ ] **Foundation Setup**: Project structure, dependencies, and shared utilities (config, SRT, logging)
- [ ] **Audio Extraction Module**: FFmpeg integration for video → audio conversion
- [ ] **Whisper Integration**: Speech recognition with chunking for long videos
- [ ] **LLM Provider Abstraction**: Unified interface for LM Studio/Ollama with retry logic
- [ ] **Translation Module**: Context-aware translation with terminology dictionary support
- [ ] **Correction & Summarization**: LLM-based subtitle cleaning and context extraction
- [ ] **CLI Commands**: Click-based commands for all modules with shared options
- [ ] **Batch Processing**: Directory scanning and parallel execution support
- [ ] **Testing & Documentation**: Unit tests, integration tests, and usage examples
- [ ] **Docker & Deployment**: Containerization with pre-configured environment

## Dependencies

### Critical External Dependencies
- **FFmpeg**: Must be pre-installed (audio extraction)
- **CUDA Toolkit**: Optional but recommended (GPU acceleration)
- **LM Studio/Ollama**: Must be running locally with configured model

### Python Package Dependencies
- **openai-whisper**: Speech recognition
- **ffmpeg-python**: FFmpeg wrapper
- **click**: CLI framework
- **rich**: Progress bars and formatting
- **toml**: Configuration parsing
- **pysrt**: SRT file handling
- **requests**: LLM API calls

### Development Dependencies
- **pytest**: Testing framework
- **black**: Code formatting
- **mypy**: Type checking
- **pre-commit**: Git hooks

## Success Criteria (Technical)

### Performance Benchmarks
- 1-hour video processing < 30 minutes with GPU
- Memory usage < 8GB for standard videos
- Batch processing with 90% CPU utilization

### Quality Gates
- 100% type hint coverage
- >80% test coverage for core modules
- Zero critical security vulnerabilities
- All modules runnable independently

### Acceptance Criteria
- Successfully process test videos in Chinese, Japanese, English
- Terminology consistency >95% when using dictionaries
- Clean SRT output validating against standard parsers
- Docker container runs on fresh Ubuntu installation

## Estimated Effort

### Overall Timeline
- **Total Duration**: 3-4 weeks for MVP
- **Phase 1 (Foundation)**: 3-4 days
- **Phase 2 (Core Pipeline)**: 5-7 days
- **Phase 3 (Enhancement)**: 3-4 days
- **Phase 4 (Polish)**: 3-4 days

### Resource Requirements
- 1 developer full-time
- Access to GPU machine for testing
- Sample videos in target languages
- LM Studio with suitable model (Qwen 2.5 recommended)

### Critical Path Items
1. Whisper model download and setup
2. LLM provider configuration
3. FFmpeg installation validation
4. Docker base image preparation

## Tasks Created

- [ ] 001.md - Foundation Setup (parallel: true)
- [ ] 002.md - Configuration & Dictionary Management (parallel: false)
- [ ] 003.md - Audio Extraction Module (parallel: false)
- [ ] 004.md - Whisper Integration (parallel: true)
- [ ] 005.md - LLM Provider Abstraction (parallel: true)
- [ ] 006.md - Translation Module (parallel: false)
- [ ] 007.md - Correction & Summarization Modules (parallel: true)
- [ ] 008.md - CLI Commands & Batch Processing (parallel: false)
- [ ] 009.md - Testing & Documentation (parallel: false)
- [ ] 010.md - Docker & Deployment (parallel: false)

Total tasks: 10
Parallel tasks: 4
Sequential tasks: 6
Estimated total effort: 82 hours