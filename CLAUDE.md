# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Xiaozhi ESP32 is an MCP-based AI chatbot project for ESP32 microcontrollers, supporting 70+ development boards. It implements voice interaction using offline wake words, streaming ASR + LLM + TTS, and IoT device control through MCP (Model Context Protocol).

## Build System and Commands

This project uses ESP-IDF build system with CMake:

- **Build project**: `idf.py build`
- **Flash firmware**: `idf.py flash`
- **Monitor output**: `idf.py monitor`
- **Full build and flash**: `idf.py build flash monitor`
- **Clean build**: `idf.py clean`
- **Set target chip**: `idf.py set-target esp32s3` (or esp32, esp32c3, esp32p4)
- **Build specific board**: `python scripts/release.py [board-directory-name]`

### Important Build Notes

- Default partition table: `partitions/v1/16m.csv` (16MB flash)
- Target chips supported: ESP32, ESP32-S3, ESP32-C3, ESP32-P4
- Project version: 1.8.8 (defined in root CMakeLists.txt)
- Uses ESP-IDF v5.4+ with Google C++ code style

## Architecture

### Core Components

- **main/application.cc/h**: Main application entry point and device state management
- **main/boards/**: Board-specific implementations for 70+ supported development boards
  - Each board has: `xxx_board.cc`, `config.h`, `config.json`, optional `README.md`
  - Base classes: `Board` → `WifiBoard`/`Ml307Board`/`DualNetworkBoard`
- **main/audio/**: Audio processing pipeline with codecs and processors
  - Codecs: ES8311, ES8374, ES8388, etc.
  - Processors: AFE (Audio Front End), wake word detection
- **main/display/**: Display drivers for LCD/OLED screens
- **main/protocols/**: Communication protocols (WebSocket, MQTT+UDP)
- **main/mcp_server.cc/h**: MCP protocol implementation for IoT device control

### Board Registration System

Boards are registered using `DECLARE_BOARD(ClassName)` macro and inherit from base board classes. Each board implements:
- `GetAudioCodec()`: Audio hardware interface
- `GetDisplay()`: Display hardware interface  
- `GetBacklight()`: Backlight control interface

### MCP Device Control

The project implements MCP (Model Context Protocol) for AI-controlled device operations:
- Tools are registered via `McpServer::AddTool(name, description, properties, callback)`
- Supports parameter types: boolean, integer, string
- Example tools: speaker control, LED control, motor control, GPIO operations

## Development Workflow

### Creating Custom Boards

1. Create directory in `main/boards/my-board/`
2. Implement board class inheriting from `WifiBoard` or `Ml307Board`
3. Create `config.h` with pin mappings and hardware configuration
4. Create `config.json` with target chip and build settings
5. Use `DECLARE_BOARD(MyBoardClass)` to register the board

### Key Configuration Files

- **sdkconfig.defaults**: Base ESP-IDF configuration optimized for size and performance
- **partitions/v1/**: Partition tables for different flash sizes (4MB, 8MB, 16MB, 32MB)
- **managed_components/**: Third-party ESP-IDF components

### Testing and Validation

- Monitor serial output with `idf.py monitor`
- Check device connectivity to xiaozhi.me official server
- Validate MCP tool registration and functionality
- Test audio pipeline (wake word → ASR → LLM → TTS)

## Important Notes

- Never directly overwrite existing board configurations - always create new board types for custom hardware
- Each board has unique OTA upgrade channels based on board identifier
- Google C++ code style is enforced - ensure compliance before commits
- The project supports multiple languages: Chinese, English, Japanese

## 中文
-使用中文来回答我的所有问题