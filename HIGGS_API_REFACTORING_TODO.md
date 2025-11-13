# Higgs Audio API Refactoring TODO

**Project**: AhBearStudios_Core2
**Target Path**: `Assets/com.ahbearstudios.tooling.higgsaudio/PythonScripts/`
**Goal**: Refactor monolithic `higgs_audio_api.py` into modular architecture + add tensor processing

---

## 📋 Overview

This document guides the refactoring of the Higgs Audio API from a single 800+ line file into a clean, modular architecture with proper tensor handling for PyTorch/numpy compatibility.

**Benefits**:
- ✅ Easier maintenance and testing
- ✅ Better separation of concerns
- ✅ Proper tensor dimension handling (fixes audio format issues)
- ✅ Reusable components
- ✅ Clearer code organization

---

## 📁 Target Directory Structure

```
Assets/com.ahbearstudios.tooling.higgsaudio/PythonScripts/
├── higgs_audio_api.py          # NEW: Thin orchestrator (main entry point)
├── config.py                   # NEW: Configuration management
├── requirements.txt            # UPDATED: Add torch
├── models/
│   ├── __init__.py            # NEW: Package init
│   ├── requests.py            # NEW: Request models
│   └── responses.py           # NEW: Response models
├── services/
│   ├── __init__.py            # NEW: Package init
│   ├── engine_service.py      # NEW: Higgs Audio engine wrapper
│   ├── voice_service.py       # NEW: Voice management
│   └── tts_service.py         # NEW: TTS generation logic
├── utils/
│   ├── __init__.py            # NEW: Package init
│   ├── audio_processing.py    # NEW: Tensor handling (CRITICAL)
│   ├── emotion_parser.py      # NEW: Emotion tag parsing
│   └── logging_config.py      # NEW: Logging setup
├── routes/
│   ├── __init__.py            # NEW: Package init
│   ├── health.py              # NEW: Health endpoint
│   ├── tts.py                 # NEW: TTS endpoints
│   └── voice.py               # NEW: Voice endpoints
└── voices/                     # EXISTING: Voice storage directory
```

---

## 🚀 Step-by-Step Implementation

### **Phase 1: Prerequisites and Setup**

#### ✅ Task 1.1: Backup Current Implementation
```bash
cd Assets/com.ahbearstudios.tooling.higgsaudio/PythonScripts/
cp higgs_audio_api.py higgs_audio_api.py.backup
```

**Verification**: Confirm backup file exists

---

#### ✅ Task 1.2: Update requirements.txt
**File**: `requirements.txt`

**Action**: Add PyTorch dependency
```txt
# Add this line to requirements.txt
torch>=2.0.0

# If using CUDA/GPU, use:
# torch>=2.0.0 --index-url https://download.pytorch.org/whl/cu118
```

**Verification**:
```bash
pip install -r requirements.txt
python -c "import torch; print(f'PyTorch {torch.__version__} installed')"
```

---

#### ✅ Task 1.3: Create Directory Structure
```bash
cd Assets/com.ahbearstudios.tooling.higgsaudio/PythonScripts/

# Create new directories
mkdir -p models
mkdir -p services
mkdir -p utils
mkdir -p routes

# Create __init__.py files for Python packages
touch models/__init__.py
touch services/__init__.py
touch utils/__init__.py
touch routes/__init__.py
```

**Verification**: Run `tree` or `ls -R` to confirm structure

---

### **Phase 2: Extract Utilities (No Dependencies)**

These modules have no dependencies on services, so extract them first.

---

#### ✅ Task 2.1: Create config.py
**File**: `config.py`

**Action**: Extract all configuration constants from `higgs_audio_api.py`

**What to extract**:
- Lines 1-30: `API_VERSION`, model paths, server config
- Lines 32-40: Voice storage path
- Lines 42-48: Default TTS parameters
- Lines 50-55: Built-in voices registry

**Code to create**: See reference implementation in "Reference Code" section below (Section A)

**Verification**:
```python
from config import API_VERSION, HIGGS_MODEL_PATH
print(f"Config loaded: v{API_VERSION}, Model: {HIGGS_MODEL_PATH}")
```

---

#### ✅ Task 2.2: Create utils/logging_config.py
**File**: `utils/logging_config.py`

**Action**: Extract logging setup

**What to extract**:
- Lines 20-30: Logging configuration from `higgs_audio_api.py`

**Code to create**: See reference implementation in Section B

**Verification**:
```python
from utils.logging_config import setup_logging
logger = setup_logging("INFO")
logger.info("Test log message")
```

---

#### ✅ Task 2.3: Create utils/emotion_parser.py
**File**: `utils/emotion_parser.py`

**Action**: Extract emotion parsing functions

**What to extract**:
- Function `parse_emotion_tags()` (lines ~170-190)
- Function `emotion_to_scene_description()` (lines ~192-212)
- Function `build_system_message_with_profile()` (lines ~214-235)

**Code to create**: See reference implementation in Section C

**Verification**:
```python
from utils.emotion_parser import parse_emotion_tags, emotion_to_scene_description
text, emotion = parse_emotion_tags("[happy] Hello world!")
print(f"Text: {text}, Emotion: {emotion}")
```

---

#### ✅ Task 2.4: Create utils/audio_processing.py (CRITICAL - Tensor Handling)
**File**: `utils/audio_processing.py`

**Action**: Create new tensor handling utilities

**This is the KEY file for fixing tensor dimension issues**

**Code to create**: See reference implementation in Section D

**What this does**:
- Normalizes PyTorch tensors from Higgs Audio (handles [B,C,S], [C,S], [S] formats)
- Converts tensors to numpy arrays for soundfile
- Handles GPU→CPU transfers
- Clips audio to prevent distortion
- Generates mock audio for dev mode

**Verification**:
```python
import torch
from utils.audio_processing import normalize_audio_tensor

# Test various tensor formats
tensor_3d = torch.randn(1, 1, 48000)  # [batch, channels, samples]
tensor_2d = torch.randn(1, 48000)     # [channels, samples]
tensor_1d = torch.randn(48000)        # [samples]

for t in [tensor_3d, tensor_2d, tensor_1d]:
    normalized = normalize_audio_tensor(t)
    print(f"Input: {t.shape} → Output: {normalized.shape} (numpy)")
```

---

### **Phase 3: Extract Models (No Business Logic)**

---

#### ✅ Task 3.1: Create models/requests.py
**File**: `models/requests.py`

**Action**: Extract Pydantic request models

**What to extract**:
- Class `TTSRequest` (lines ~240-258)

**Code to create**: See reference implementation in Section E

**Verification**:
```python
from models.requests import TTSRequest
req = TTSRequest(text="Hello world", voiceId="belinda")
print(req.dict())
```

---

#### ✅ Task 3.2: Create models/responses.py
**File**: `models/responses.py`

**Action**: Extract Pydantic response models

**What to extract**:
- Class `TTSResponse` (lines ~260-272)
- Class `VoiceCloneResponse` (lines ~274-278)
- Class `VoiceInfo` (lines ~280-286)
- Class `VoiceListResponse` (lines ~288-292)

**Code to create**: See reference implementation in Section F

**Add new model**:
```python
class HealthResponse(BaseModel):
    """Response model for health check"""
    status: str
    version: str
    mode: str
    engine_loaded: bool
    voices_available: int
    message: str
    engine_info: dict
```

**Verification**:
```python
from models.responses import TTSResponse
resp = TTSResponse(
    audioBase64="test",
    durationSeconds=1.0,
    sampleRate=24000,
    channels=1,
    voiceId="belinda"
)
print(resp.dict())
```

---

### **Phase 4: Extract Services (Business Logic)**

---

#### ✅ Task 4.1: Create services/engine_service.py
**File**: `services/engine_service.py`

**Action**: Extract Higgs Audio engine initialization logic

**What to extract**:
- Lifespan startup logic (lines ~294-380) - engine initialization
- Engine validation logic

**Code to create**: See reference implementation in Section G

**Key responsibilities**:
- Initialize Higgs Audio SDK
- Handle production vs development mode
- Validate model paths
- Provide engine instance to other services

**Verification**:
```python
from services.engine_service import HiggsEngineService
service = HiggsEngineService()
is_prod = service.initialize(
    "bosonai/higgs-audio-v2-generation-3B-base",
    "bosonai/higgs-audio-v2-tokenizer"
)
print(f"Production mode: {is_prod}")
```

---

#### ✅ Task 4.2: Create services/voice_service.py
**File**: `services/voice_service.py`

**Action**: Extract voice management logic

**What to extract**:
- Function `save_voice_metadata()` (lines ~58-70)
- Function `load_voice_metadata()` (lines ~72-85)
- Function `discover_voices_from_disk()` (lines ~87-110)
- Voice registry management

**Code to create**: See reference implementation in Section H

**Key responsibilities**:
- Voice registry (in-memory + disk persistence)
- Save/load voice metadata
- Discover voices on startup
- Delete voices

**Verification**:
```python
from services.voice_service import VoiceService
service = VoiceService()
print(f"Found {len(service.list_voices())} voices")
```

---

#### ✅ Task 4.3: Create services/tts_service.py
**File**: `services/tts_service.py`

**Action**: Extract TTS generation orchestration logic

**What to extract**:
- Main TTS generation logic from `/generate` endpoint (lines ~430-650)
- ChatML sample building logic
- Audio extraction logic

**Code to create**: See reference implementation in Section I

**CRITICAL**: This is where tensor normalization gets integrated!

**Key section** (must use tensor handling):
```python
# Extract audio from response
audio_data, sample_rate = self._extract_audio_from_response(response)

# ✅ NORMALIZE TENSOR DIMENSIONS (handles PyTorch tensors)
from utils.audio_processing import normalize_audio_tensor
audio_np = normalize_audio_tensor(audio_data)

# Convert to base64 WAV
from utils.audio_processing import audio_to_wav_base64
audio_base64 = audio_to_wav_base64(audio_np, sample_rate)
```

**Verification**:
```python
from services.tts_service import TTSService
from services.engine_service import HiggsEngineService
from services.voice_service import VoiceService

engine_svc = HiggsEngineService()
voice_svc = VoiceService()
tts_svc = TTSService(engine_svc, voice_svc)

# Test generation
result = tts_svc.generate(
    text="Hello world",
    voice_id="belinda",
    scene_description="Quiet room",
    profile_description=None,
    temperature=0.3,
    top_p=0.95,
    top_k=50,
    max_new_tokens=2048,
    seed=None,
    emotion=None,
    ras_win_len=7,
    ras_max_num_repeat=2,
    ref_audio_in_system_message=False
)
audio_base64, duration, sample_rate, emotion, seed, voice_not_found = result
print(f"Generated {duration:.2f}s audio")
```

---

### **Phase 5: Create API Routes**

---

#### ✅ Task 5.1: Create routes/health.py
**File**: `routes/health.py`

**Action**: Extract health check endpoint

**What to extract**:
- `/health` endpoint (lines ~382-398)

**Code to create**: See reference implementation in Section J

**Verification**:
```bash
# After starting server
curl http://localhost:8000/health
```

---

#### ✅ Task 5.2: Create routes/tts.py
**File**: `routes/tts.py`

**Action**: Extract TTS generation endpoint

**What to extract**:
- `/generate` endpoint (lines ~400-680)

**Code to create**:
```python
"""TTS generation endpoints"""

from fastapi import APIRouter, HTTPException, Depends
import logging

from models.requests import TTSRequest
from models.responses import TTSResponse
from services.tts_service import TTSService
from services.engine_service import HiggsEngineService
from services.voice_service import VoiceService

logger = logging.getLogger(__name__)
router = APIRouter()

# Dependency injection
def get_tts_service(
    engine_service: HiggsEngineService = Depends(),
    voice_service: VoiceService = Depends()
) -> TTSService:
    return TTSService(engine_service, voice_service)


@router.post("/generate", response_model=TTSResponse)
async def generate_audio(
    request: TTSRequest,
    tts_service: TTSService = Depends(get_tts_service)
):
    """Generate TTS audio from text"""
    try:
        logger.info(f"TTS request: text='{request.text[:50]}...', voice={request.voiceId}")

        # Call service
        result = tts_service.generate(
            text=request.text,
            voice_id=request.voiceId,
            scene_description=request.sceneDescription,
            profile_description=request.profileDescription,
            temperature=request.temperature,
            top_p=request.topP,
            top_k=request.topK,
            max_new_tokens=request.maxNewTokens,
            seed=request.seed,
            emotion=request.emotion,
            ras_win_len=request.rasWinLen,
            ras_max_num_repeat=request.rasWinMaxNumRepeat,
            ref_audio_in_system_message=request.refAudioInSystemMessage
        )

        audio_base64, duration, sample_rate, emotion, seed, voice_not_found = result

        return TTSResponse(
            audioBase64=audio_base64,
            durationSeconds=duration,
            sampleRate=sample_rate,
            channels=1,
            voiceId=request.voiceId,
            emotion=emotion,
            seed=seed,
            voiceNotFound=voice_not_found
        )

    except Exception as e:
        logger.error(f"TTS generation failed: {e}")
        raise HTTPException(status_code=500, detail=str(e))
```

**Verification**:
```bash
curl -X POST http://localhost:8000/generate \
  -H "Content-Type: application/json" \
  -d '{"text":"Hello world","voiceId":"belinda"}'
```

---

#### ✅ Task 5.3: Create routes/voice.py
**File**: `routes/voice.py`

**Action**: Extract voice management endpoints

**What to extract**:
- `/voice/clone` endpoint (lines ~682-750)
- `/voice/list` endpoint (lines ~752-770)
- `/voice/delete/{voice_id}` endpoint (lines ~772-820)

**Code to create**:
```python
"""Voice management endpoints"""

from fastapi import APIRouter, HTTPException, File, UploadFile, Form, Depends
import logging

from models.responses import VoiceCloneResponse, VoiceListResponse, VoiceInfo
from services.voice_service import VoiceService

logger = logging.getLogger(__name__)
router = APIRouter()


@router.post("/voice/clone", response_model=VoiceCloneResponse)
async def clone_voice(
    audio: UploadFile = File(...),
    voiceName: str = Form(...),
    transcript: str = Form(""),
    voice_service: VoiceService = Depends()
):
    """Clone a voice from reference audio"""
    try:
        logger.info(f"Voice cloning request: name='{voiceName}'")

        # Read audio bytes
        audio_bytes = await audio.read()

        # Save voice
        voice_id = voice_service.save_voice(voiceName, audio_bytes, transcript)

        return VoiceCloneResponse(voiceId=voice_id, voiceName=voiceName)

    except Exception as e:
        logger.error(f"Voice cloning failed: {e}")
        raise HTTPException(status_code=500, detail=str(e))


@router.get("/voice/list", response_model=VoiceListResponse)
async def list_voices(voice_service: VoiceService = Depends()):
    """List all available voices"""
    try:
        voices = [
            VoiceInfo(
                voiceId=voice_id,
                voiceName=info["name"],
                isBuiltIn=info["is_builtin"],
                description=info.get("description")
            )
            for voice_id, info in voice_service.list_voices().items()
        ]

        return VoiceListResponse(voices=voices)

    except Exception as e:
        logger.error(f"Failed to list voices: {e}")
        raise HTTPException(status_code=500, detail=str(e))


@router.delete("/voice/delete/{voice_id}")
async def delete_voice(
    voice_id: str,
    voice_service: VoiceService = Depends()
):
    """Delete a cloned voice"""
    try:
        logger.info(f"Delete voice request: voice_id={voice_id}")

        # Check if voice exists
        if not voice_service.voice_exists(voice_id):
            raise HTTPException(status_code=404, detail=f"Voice '{voice_id}' not found")

        # Check if built-in
        voice_info = voice_service.get_voice(voice_id)
        if voice_info.get("is_builtin", False):
            raise HTTPException(status_code=403, detail=f"Cannot delete built-in voice '{voice_id}'")

        # Delete
        success = voice_service.delete_voice(voice_id)

        if success:
            return {"success": True, "voiceId": voice_id}
        else:
            raise HTTPException(status_code=500, detail="Failed to delete voice")

    except HTTPException:
        raise
    except Exception as e:
        logger.error(f"Failed to delete voice '{voice_id}': {e}")
        raise HTTPException(status_code=500, detail=str(e))
```

**Verification**:
```bash
# List voices
curl http://localhost:8000/voice/list

# Clone voice (with test audio file)
curl -X POST http://localhost:8000/voice/clone \
  -F "audio=@test_voice.wav" \
  -F "voiceName=TestVoice" \
  -F "transcript=This is a test"

# Delete voice
curl -X DELETE http://localhost:8000/voice/delete/testvoice_12345678
```

---

### **Phase 6: Create Main Orchestrator**

---

#### ✅ Task 6.1: Replace higgs_audio_api.py with Thin Orchestrator
**File**: `higgs_audio_api.py`

**Action**: Replace entire file with new orchestrator

**Code to create**: See reference implementation in Section K

**Key changes**:
- Imports from new modules
- Creates service instances
- Registers routes
- Dependency injection for services
- Minimal logic (all business logic in services)

**What gets removed**:
- ❌ All function definitions (moved to services/utils)
- ❌ All model classes (moved to models/)
- ❌ All endpoint logic (moved to routes/)
- ❌ Voice registry management (moved to voice_service)
- ❌ Engine initialization details (moved to engine_service)

**What remains**:
- ✅ FastAPI app setup
- ✅ CORS configuration
- ✅ Lifespan management (delegates to services)
- ✅ Route registration
- ✅ Service instantiation

**Expected size**: ~100-150 lines (down from 800+)

**Verification**:
```python
# Check imports work
python -c "from higgs_audio_api import app; print('Import successful')"

# Check app structure
python -c "from higgs_audio_api import app; print(f'Routes: {[r.path for r in app.routes]}')"
```

---

### **Phase 7: Testing and Validation**

---

#### ✅ Task 7.1: Unit Test Each Module
**Create**: `tests/` directory (optional but recommended)

**Test each module independently**:

```python
# Test config
from config import API_VERSION
assert API_VERSION == "1.1.0"

# Test emotion parser
from utils.emotion_parser import parse_emotion_tags
text, emotion = parse_emotion_tags("[happy] Hello!")
assert text == "Hello!"
assert emotion == "happy"

# Test tensor normalization
import torch
from utils.audio_processing import normalize_audio_tensor
tensor = torch.randn(1, 1, 48000)
result = normalize_audio_tensor(tensor)
assert result.shape == (48000,)  # Should be 1D numpy array

# Test voice service
from services.voice_service import VoiceService
service = VoiceService()
assert "belinda" in service.list_voices()

# Test engine service
from services.engine_service import HiggsEngineService
service = HiggsEngineService()
# Will fall back to dev mode if SDK not available
assert service.is_production_mode() in [True, False]
```

---

#### ✅ Task 7.2: Integration Test - Start Server
```bash
cd Assets/com.ahbearstudios.tooling.higgsaudio/PythonScripts/
python higgs_audio_api.py
```

**Expected output**:
```
============================================================
Higgs Audio REST API Starting... (v1.1.0)
============================================================
✓ Higgs Audio SDK found in Python path
✓ Initializing Higgs Audio engine...
✓ Model: bosonai/higgs-audio-v2-generation-3B-base
✓ Audio tokenizer: bosonai/higgs-audio-v2-tokenizer
✓ Loading models (this may take a moment)...
✓✓✓ PRODUCTION MODE ACTIVE (API v1.1.0) ✓✓✓
✓ Voice storage: /path/to/voices
============================================================
🔍 Scanning for voices on disk...
✓ Voice discovery complete: 1 voice(s) restored from disk
============================================================
INFO:     Started server process [12345]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

---

#### ✅ Task 7.3: Integration Test - Health Check
```bash
curl http://localhost:8000/health | jq
```

**Expected response**:
```json
{
  "status": "healthy",
  "version": "1.1.0",
  "mode": "production",
  "engine_loaded": true,
  "voices_available": 1,
  "message": "Higgs Audio SDK active - real TTS generation",
  "engine_info": {
    "engine_type": "<class 'boson_multimodal.serve.serve_engine.HiggsAudioServeEngine'>",
    "has_generate": true
  }
}
```

---

#### ✅ Task 7.4: Integration Test - TTS Generation
```bash
curl -X POST http://localhost:8000/generate \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Hello world, this is a test.",
    "voiceId": "belinda",
    "temperature": 0.3,
    "topP": 0.95,
    "topK": 50
  }' | jq '.durationSeconds, .sampleRate, .seed'
```

**Expected response**:
```json
2.5
24000
1234567890
```

**Verify tensor handling worked**:
Check logs for:
```
✓ Tensor detected: shape=torch.Size([1, 1, 60000]), device=cuda:0
✓ Removed batch dimension: shape=torch.Size([1, 60000])
✓ Converted to numpy: shape=(1, 60000)
✓ Extracted mono channel: shape=(60000,)
✓ Final normalized audio: shape=(60000,), dtype=float32
✓ Generated 2.50s of audio using Higgs Audio
```

---

#### ✅ Task 7.5: Integration Test - Voice Management
```bash
# Create test audio file (1 second of sine wave)
python -c "
import numpy as np
import soundfile as sf
t = np.linspace(0, 1, 24000)
audio = 0.5 * np.sin(2 * np.pi * 440 * t)
sf.write('test_voice.wav', audio, 24000)
"

# Clone voice
curl -X POST http://localhost:8000/voice/clone \
  -F "audio=@test_voice.wav" \
  -F "voiceName=TestVoice" \
  -F "transcript=This is a test voice"

# List voices
curl http://localhost:8000/voice/list | jq '.voices[].voiceName'

# Delete test voice
curl -X DELETE http://localhost:8000/voice/delete/testvoice_XXXXXXXX
```

---

#### ✅ Task 7.6: Regression Test - Unity Integration
**From Unity Editor**:

1. Ensure Unity TTS client still works with refactored API
2. Test voice cloning from Unity
3. Test emotion tags
4. Test profile descriptions
5. Verify audio quality (no distortion from tensor issues)

---

### **Phase 8: Cleanup and Documentation**

---

#### ✅ Task 8.1: Update README/Documentation
**File**: Create or update `README.md` in PythonScripts folder

**Add sections**:
- Architecture overview
- Directory structure explanation
- How to add new endpoints
- How to add new services
- Testing instructions

---

#### ✅ Task 8.2: Archive Old Implementation
```bash
# Move backup to archive folder
mkdir -p archive
mv higgs_audio_api.py.backup archive/higgs_audio_api_monolithic_$(date +%Y%m%d).py
```

---

#### ✅ Task 8.3: Update Docker Configuration (if applicable)
**File**: `Dockerfile` or docker-compose.yml

**Update**:
- Ensure new directory structure is included in Docker image
- Verify requirements.txt is installed
- Test Docker build and run

---

## 📚 Reference Code Sections

### Section A: config.py
```python
"""
Configuration module for Higgs Audio API
Handles environment variables and application settings
"""

import os
from pathlib import Path

# API Version (Semantic Versioning)
API_VERSION = "1.1.0"

# Higgs Audio Model Configuration
HIGGS_MODEL_PATH = os.getenv(
    "HIGGS_MODEL_PATH",
    "bosonai/higgs-audio-v2-generation-3B-base"
)
HIGGS_AUDIO_TOKENIZER_PATH = os.getenv(
    "HIGGS_AUDIO_TOKENIZER_PATH",
    "bosonai/higgs-audio-v2-tokenizer"
)

# Server Configuration
API_HOST = os.getenv("HIGGS_API_HOST", "0.0.0.0")
API_PORT = int(os.getenv("HIGGS_API_PORT", "8000"))

# Voice Storage
VOICE_STORAGE_PATH = Path(os.getenv("VOICE_STORAGE_PATH", "./voices"))
VOICE_STORAGE_PATH.mkdir(exist_ok=True)

# CORS Configuration
CORS_ORIGINS = os.getenv("CORS_ORIGINS", "*").split(",")

# Logging Configuration
LOG_LEVEL = os.getenv("LOG_LEVEL", "INFO")

# Default TTS Parameters
DEFAULT_TEMPERATURE = 0.3
DEFAULT_TOP_P = 0.95
DEFAULT_TOP_K = 50
DEFAULT_MAX_NEW_TOKENS = 2048
DEFAULT_SCENE_DESCRIPTION = "Audio is recorded from a quiet room."

# Built-in voices
BUILTIN_VOICES = {
    "belinda": {
        "name": "Belinda",
        "is_builtin": True,
        "description": "Default female voice"
    }
}
```

### Section B: utils/logging_config.py
```python
"""
Logging configuration for Higgs Audio API
"""

import logging
import sys


def setup_logging(log_level: str = "INFO"):
    """
    Configure logging for the application

    Args:
        log_level: Logging level (DEBUG, INFO, WARNING, ERROR, CRITICAL)
    """
    logging.basicConfig(
        level=getattr(logging, log_level.upper()),
        format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
        handlers=[
            logging.StreamHandler(sys.stdout)
        ]
    )

    # Reduce noise from third-party libraries
    logging.getLogger("transformers").setLevel(logging.WARNING)
    logging.getLogger("urllib3").setLevel(logging.WARNING)
    logging.getLogger("httpx").setLevel(logging.WARNING)

    return logging.getLogger(__name__)
```

### Section C: utils/emotion_parser.py
(Already provided in previous message - copy from there)

### Section D: utils/audio_processing.py
(Already provided in previous message - copy from there)

### Section E: models/requests.py
(Already provided in previous message - copy from there)

### Section F: models/responses.py
(Already provided in previous message - copy from there)

### Section G: services/engine_service.py
(Already provided in previous message - copy from there)

### Section H: services/voice_service.py
(Already provided in previous message - copy from there)

### Section I: services/tts_service.py
(Already provided in previous message - copy from there)

### Section J: routes/health.py
(Already provided in previous message - copy from there)

### Section K: New higgs_audio_api.py (Main Orchestrator)
```python
"""
Higgs Audio REST API - Main Orchestrator
Coordinates services and routes for TTS generation
"""

from fastapi import FastAPI, Depends
from fastapi.middleware.cors import CORSMiddleware
from contextlib import asynccontextmanager

from config import API_VERSION, API_HOST, API_PORT, CORS_ORIGINS, LOG_LEVEL
from config import HIGGS_MODEL_PATH, HIGGS_AUDIO_TOKENIZER_PATH
from utils.logging_config import setup_logging
from services.engine_service import HiggsEngineService
from services.voice_service import VoiceService
from services.tts_service import TTSService
from routes import health, tts, voice

# Setup logging
logger = setup_logging(LOG_LEVEL)

# Global services (initialized in lifespan)
engine_service: HiggsEngineService = None
voice_service: VoiceService = None
tts_service: TTSService = None


@asynccontextmanager
async def lifespan(app: FastAPI):
    """Application lifespan handler"""
    global engine_service, voice_service, tts_service

    # Startup
    logger.info("=" * 60)
    logger.info(f"Higgs Audio REST API Starting... (v{API_VERSION})")
    logger.info("=" * 60)

    # Initialize services
    engine_service = HiggsEngineService()
    voice_service = VoiceService()

    # Initialize engine
    is_production = engine_service.initialize(HIGGS_MODEL_PATH, HIGGS_AUDIO_TOKENIZER_PATH)

    # Initialize TTS service
    tts_service = TTSService(engine_service, voice_service)

    if is_production:
        logger.info(f"✓✓✓ PRODUCTION MODE ACTIVE (API v{API_VERSION}) ✓✓✓")
    else:
        logger.warning(f"⚠ DEVELOPMENT MODE (API v{API_VERSION})")

    logger.info(f"✓ Voice storage: {voice_service.storage_path.absolute()}")
    logger.info("=" * 60)

    yield  # Server is running

    # Shutdown
    logger.info("Shutting down Higgs Audio API server")
    engine_service.cleanup()


# Initialize FastAPI app
app = FastAPI(
    title="Higgs Audio TTS API",
    description="REST API wrapper for Higgs Audio text-to-speech",
    version=API_VERSION,
    lifespan=lifespan
)

# Configure CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=CORS_ORIGINS,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)


# Dependency injection functions
def get_engine_service() -> HiggsEngineService:
    return engine_service


def get_voice_service() -> VoiceService:
    return voice_service


def get_tts_service() -> TTSService:
    return tts_service


# Register routes with dependency injection
app.include_router(
    health.router,
    dependencies=[Depends(get_engine_service), Depends(get_voice_service)]
)
app.include_router(
    tts.router,
    dependencies=[Depends(get_tts_service)]
)
app.include_router(
    voice.router,
    dependencies=[Depends(get_voice_service)]
)


if __name__ == "__main__":
    import uvicorn

    logger.info(f"Starting Higgs Audio API server on {API_HOST}:{API_PORT}")
    uvicorn.run(app, host=API_HOST, port=API_PORT, log_level="info")
```

---

## 🎯 Success Criteria

✅ **All tests pass** (Tasks 7.1-7.6)
✅ **No regression** - Unity client works identically
✅ **Tensor handling works** - No audio distortion, proper format conversion
✅ **Server starts successfully** in both production and development modes
✅ **Code is more maintainable** - Each file has single responsibility
✅ **Logs show proper tensor normalization** when generating audio

---

## 🔍 Common Issues and Solutions

### Issue 1: Import errors after refactoring
**Problem**: `ModuleNotFoundError: No module named 'services'`

**Solution**: Ensure all `__init__.py` files are created and Python can find modules
```bash
# From PythonScripts directory
export PYTHONPATH="${PYTHONPATH}:$(pwd)"
python higgs_audio_api.py
```

### Issue 2: Tensor dimension errors
**Problem**: `ValueError: Unexpected tensor dimensions`

**Solution**: Check `utils/audio_processing.py` is imported correctly in `services/tts_service.py`
```python
# In tts_service.py, ensure this import exists:
from utils.audio_processing import normalize_audio_tensor, audio_to_wav_base64
```

### Issue 3: Dependency injection not working
**Problem**: Services are None in routes

**Solution**: Ensure global services are initialized in lifespan and dependency functions return them

### Issue 4: Audio still distorted after refactoring
**Problem**: Audio quality issues persist

**Solution**: Check logs for tensor normalization messages. Should see:
```
✓ Tensor detected: shape=...
✓ Removed batch dimension: ...
✓ Extracted mono channel: ...
✓ Final normalized audio: shape=(N,), dtype=float32
```

If not seeing these logs, tensor normalization is not being called.

---

## 📝 Notes for Next Claude Session

When starting a new session with repository access:

1. **Start with**: "I need to refactor the Higgs Audio API according to HIGGS_API_REFACTORING_TODO.md"
2. **Provide context**: Share this TODO file
3. **Enable repo access**: Make sure Claude can read from `Assets/com.ahbearstudios.tooling.higgsaudio/PythonScripts/`
4. **Work incrementally**: Do one phase at a time, verify each step
5. **Test frequently**: Run tests after each phase completion

**Key files to review first**:
- Current `higgs_audio_api.py` (understand current structure)
- This TODO document (follow step-by-step)
- Test with Unity client after Phase 7 completion

---

## 🚀 Quick Start Commands for New Session

```bash
# Navigate to project
cd path/to/AhBearStudios_Core2
cd Assets/com.ahbearstudios.tooling.higgsaudio/PythonScripts/

# Create backup
cp higgs_audio_api.py higgs_audio_api.py.backup

# Install dependencies
pip install torch>=2.0.0

# Follow TODO steps 1.3 onwards...
```

---

**Document Version**: 1.0
**Created**: 2025
**For**: AhBearStudios_Core2 Higgs Audio API Refactoring
**Estimated Time**: 4-6 hours for complete refactoring + testing
