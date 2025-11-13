# Higgs Audio API - Complete Refactoring Guide

**Project**: AhBearStudios_Core2
**Target Path**: `Assets/com.ahbearstudios.tooling.higgsaudio/PythonScripts/`
**Goal**: Refactor `higgs_audio_api.py` with modular architecture + ChatML fixes + tensor processing

**Document Version**: 2.0 (Combined & Complete)
**Estimated Effort**: 6-8 hours total

---

## 📋 Executive Summary

This guide combines two critical refactorings:

1. **ChatML Fixes** (CRITICAL - 5 issues identified) ⚠️
   - Fix SDK object usage
   - Fix audio encoding (base64 vs file paths)
   - Fix message roles
   - Add missing parameters
   - Add multi-speaker support

2. **Modular Architecture** (Maintainability)
   - Split 800+ line monolith into modules
   - Add tensor processing utilities
   - Improve testability

**Benefits**:
- ✅ Better voice cloning quality (ChatML fixes)
- ✅ Proper audio termination (stop strings)
- ✅ True multi-speaker support
- ✅ Easier maintenance (modular structure)
- ✅ Proper tensor dimension handling
- ✅ Reusable components

---

## 🚨 Critical Issues (ChatML Problems)

### **Issue 1: Wrong Object Types** ❌
**Current**: Uses plain Python dicts
**Should**: Use `ChatMLSample`, `Message`, `AudioContent` objects
**Impact**: Fragile, no validation, may break with SDK updates

### **Issue 2: Wrong Audio Format** ❌
**Current**: `{"audio_url": str(audio_path)}`
**Should**: `AudioContent(raw_audio=base64_audio)`
**Impact**: Reference audio not loaded correctly, voice cloning fails

### **Issue 3: Wrong Message Roles** ❌
**Current**: Reference text in `user` role
**Should**: Reference text in `system` role
**Impact**: Breaks conversation flow, confuses model

### **Issue 4: Missing Stop Strings** ❌
**Current**: No `stop_strings` parameter
**Should**: `stop_strings=["<|end_of_text|>", "<|eot_id|>"]`
**Impact**: Runaway generation, wasted computation

### **Issue 5: Limited Multi-Speaker** ❌
**Current**: Single boolean flag
**Should**: Two distinct modes (system_context + conversation)
**Impact**: Can't do true 2-speaker conversations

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
│   ├── chatmt_builder.py      # NEW: ChatML construction (CRITICAL)
│   ├── engine_service.py      # NEW: Higgs Audio engine wrapper
│   ├── voice_service.py       # NEW: Voice management
│   └── tts_service.py         # NEW: TTS generation logic
├── utils/
│   ├── __init__.py            # NEW: Package init
│   ├── audio_processing.py    # NEW: Tensor + base64 handling (CRITICAL)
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

## 🚀 Implementation Phases

### **PHASE 0: Prerequisites** (15 minutes)

#### ✅ Task 0.1: Backup Current Implementation
```bash
cd Assets/com.ahbearstudios.tooling.higgsaudio/PythonScripts/
cp higgs_audio_api.py higgs_audio_api.py.backup
```

#### ✅ Task 0.2: Update requirements.txt
```txt
# Add to requirements.txt:
torch>=2.0.0
```

Install:
```bash
pip install -r requirements.txt
```

#### ✅ Task 0.3: Create Directory Structure
```bash
mkdir -p models services utils routes
touch models/__init__.py services/__init__.py utils/__init__.py routes/__init__.py
```

---

### **PHASE 1: ChatML Critical Fixes** (2-3 hours) ⚠️

**Priority**: CRITICAL - Do this first for immediate quality improvements

---

#### ✅ Task 1.1: Create ChatML Builder Module

**File**: `services/chatml_builder.py`

**Purpose**: Construct proper ChatML using SDK objects (not dicts)

**Code**:

```python
"""
ChatML construction for Higgs Audio generation.
Follows official Higgs Audio SDK patterns from TTS-Audio-Suite.

Key fixes:
- Uses SDK objects (ChatMLSample, Message, AudioContent) not dicts
- Base64-encodes audio (not file paths)
- Correct message role sequence
- Includes stop strings
"""

from pathlib import Path
from typing import Optional, Tuple
from enum import Enum
import base64
import io
import logging

# Import Higgs Audio SDK objects
from boson_multimodal.data_types import ChatMLSample, Message, AudioContent
import soundfile as sf

logger = logging.getLogger(__name__)


class MultiSpeakerMode(str, Enum):
    """Multi-speaker generation modes"""
    NONE = "none"
    SYSTEM_CONTEXT = "system_context"  # Both speakers in system context
    CONVERSATION = "conversation"      # Speakers as conversation history


def load_and_encode_audio(audio_path: Path) -> str:
    """
    Load audio file and encode to base64 for Higgs Audio ChatML.

    Args:
        audio_path: Path to WAV audio file

    Returns:
        Base64-encoded WAV audio string

    Note: Higgs Audio expects base64-encoded audio in AudioContent.raw_audio,
          NOT file paths in audio_url.
    """
    logger.info(f"Loading and encoding audio: {audio_path}")

    # Load audio file
    audio_data, sample_rate = sf.read(str(audio_path))

    # Convert to WAV bytes
    buffer = io.BytesIO()
    sf.write(buffer, audio_data, sample_rate, format='WAV')
    buffer.seek(0)

    # Encode to base64
    audio_base64 = base64.b64encode(buffer.read()).decode('utf-8')

    logger.info(f"Audio encoded: {len(audio_base64)} bytes (base64)")
    return audio_base64


def build_single_speaker_chatml(
    text: str,
    system_prompt: str,
    reference_audio_base64: Optional[str] = None,
    reference_transcript: Optional[str] = None
) -> ChatMLSample:
    """
    Build ChatML for single-speaker generation with optional voice cloning.

    Pattern follows TTS-Audio-Suite higgs_audio.py:531-585

    Args:
        text: Target text to synthesize
        system_prompt: System generation instructions
        reference_audio_base64: Reference audio (base64-encoded WAV)
        reference_transcript: Text of reference audio

    Returns:
        ChatMLSample object ready for Higgs Audio generation

    Message sequence:
        1. System: Generation instructions
        2. System: Reference transcript (if provided)
        3. Assistant: Reference audio (if provided)
        4. User: Target text to synthesize
    """
    messages = []

    # 1. System prompt
    messages.append(Message(role="system", content=system_prompt))

    # 2-3. Reference audio (if provided)
    if reference_audio_base64:
        # Reference transcript in system message (NOT user!)
        if reference_transcript:
            messages.append(Message(role="system", content=reference_transcript))

        # Reference audio in assistant message
        audio_content = AudioContent(
            raw_audio=reference_audio_base64,  # Base64 string
            audio_url=""  # Empty when using raw_audio
        )
        messages.append(Message(role="assistant", content=[audio_content]))

        logger.info("Added reference audio to ChatML")

    # 4. Target text
    messages.append(Message(role="user", content=text))

    return ChatMLSample(messages=messages)


def build_multi_speaker_chatml(
    text: str,
    system_prompt: str,
    speaker0_audio_base64: str,
    speaker0_transcript: str,
    speaker1_audio_base64: Optional[str] = None,
    speaker1_transcript: Optional[str] = None,
    mode: MultiSpeakerMode = MultiSpeakerMode.SYSTEM_CONTEXT
) -> ChatMLSample:
    """
    Build ChatML for multi-speaker generation.

    Pattern follows TTS-Audio-Suite higgs_audio.py:357-510

    Args:
        text: Target text with [SPEAKER0] and [SPEAKER1] tags
        system_prompt: System generation instructions
        speaker0_audio_base64: Primary speaker reference audio (base64)
        speaker0_transcript: Primary speaker reference transcript
        speaker1_audio_base64: Secondary speaker reference audio (base64)
        speaker1_transcript: Secondary speaker reference transcript
        mode: Multi-speaker mode (system_context or conversation)

    Returns:
        ChatMLSample object ready for multi-speaker generation

    System Context Mode:
        - Both speakers in system messages
        - Used when speakers are known upfront

    Conversation Mode:
        - Speakers as assistant messages
        - Used for dialogue scenarios
    """
    messages = []

    # System prompt
    messages.append(Message(role="system", content=system_prompt))

    if mode == MultiSpeakerMode.SYSTEM_CONTEXT:
        # System context mode: Both speakers in system messages

        # Speaker 0
        if speaker0_transcript:
            messages.append(Message(
                role="system",
                content=f"SPEAKER0 reference: {speaker0_transcript}"
            ))
        audio0 = AudioContent(raw_audio=speaker0_audio_base64, audio_url="")
        messages.append(Message(role="system", content=[audio0]))

        # Speaker 1
        if speaker1_audio_base64:
            if speaker1_transcript:
                messages.append(Message(
                    role="system",
                    content=f"SPEAKER1 reference: {speaker1_transcript}"
                ))
            audio1 = AudioContent(raw_audio=speaker1_audio_base64, audio_url="")
            messages.append(Message(role="system", content=[audio1]))

        logger.info("Built multi-speaker ChatML (system_context mode)")

    elif mode == MultiSpeakerMode.CONVERSATION:
        # Conversation mode: Speakers as assistant messages

        # Speaker 0
        if speaker0_transcript:
            messages.append(Message(role="system", content=speaker0_transcript))
        audio0 = AudioContent(raw_audio=speaker0_audio_base64, audio_url="")
        messages.append(Message(role="assistant", content=[audio0]))

        # Speaker 1
        if speaker1_audio_base64:
            if speaker1_transcript:
                messages.append(Message(role="system", content=speaker1_transcript))
            audio1 = AudioContent(raw_audio=speaker1_audio_base64, audio_url="")
            messages.append(Message(role="assistant", content=[audio1]))

        logger.info("Built multi-speaker ChatML (conversation mode)")

    # Target text
    messages.append(Message(role="user", content=text))

    return ChatMLSample(messages=messages)


def validate_chatml(chat_sample: ChatMLSample) -> Tuple[bool, str]:
    """
    Validate ChatML structure.

    Args:
        chat_sample: ChatML sample to validate

    Returns:
        Tuple of (is_valid, error_message)
    """
    if not isinstance(chat_sample, ChatMLSample):
        return False, f"Expected ChatMLSample, got {type(chat_sample)}"

    if not chat_sample.messages:
        return False, "ChatML has no messages"

    if not all(isinstance(m, Message) for m in chat_sample.messages):
        return False, "Not all messages are Message objects"

    # Ensure at least one user message
    user_messages = [m for m in chat_sample.messages if m.role == "user"]
    if not user_messages:
        return False, "ChatML must have at least one user message"

    return True, "Valid"


def prepare_generation_params(
    chat_sample: ChatMLSample,
    max_new_tokens: int = 2048,
    temperature: float = 0.8,
    top_p: float = 0.6,
    top_k: int = 80,
    seed: Optional[int] = None,
    force_audio_gen: bool = False,
    ras_win_len: Optional[int] = 7,
    ras_max_num_repeat: int = 2
) -> dict:
    """
    Prepare generation parameters for Higgs Audio engine.

    Includes all necessary parameters and validations.

    Args:
        chat_sample: ChatML sample
        max_new_tokens: Maximum tokens to generate
        temperature: Sampling temperature
        top_p: Nucleus sampling parameter
        top_k: Top-k sampling parameter (None to disable)
        seed: Random seed (None for random)
        force_audio_gen: Force audio generation
        ras_win_len: RAS window length (None to disable)
        ras_max_num_repeat: RAS repeat limit

    Returns:
        Dict of generation parameters
    """
    # Validate top_k (None if invalid)
    top_k_value = top_k if top_k > 0 else None

    params = {
        "chat_ml_sample": chat_sample,
        "max_new_tokens": max_new_tokens,
        "temperature": temperature,
        "top_p": top_p,
        "top_k": top_k_value,  # Validated
        "stop_strings": ["<|end_of_text|>", "<|eot_id|>"],  # CRITICAL: Always include
        "force_audio_gen": force_audio_gen,
        "ras_win_len": ras_win_len,
        "ras_win_max_num_repeat": ras_max_num_repeat
    }

    # Add seed if provided
    if seed is not None:
        params["seed"] = seed

    return params
```

**Verification**:
```python
from services.chatml_builder import build_single_speaker_chatml, validate_chatml

chat_sample = build_single_speaker_chatml(
    text="Hello world",
    system_prompt="Generate audio"
)
is_valid, msg = validate_chatml(chat_sample)
print(f"Valid: {is_valid}, Message: {msg}")
```

---

#### ✅ Task 1.2: Create Audio Processing Utilities

**File**: `utils/audio_processing.py`

**Purpose**: Handle tensor normalization and base64 encoding

**Code**:

```python
"""
Audio processing utilities for tensor handling and format conversion.

Key features:
- Tensor dimension normalization (handles [B,C,S], [C,S], [S] formats)
- Base64 encoding for ChatML
- GPU→CPU transfers
- Mock audio generation for dev mode
"""

import torch
import numpy as np
import io
import base64
import soundfile as sf
import logging

logger = logging.getLogger(__name__)


def normalize_audio_tensor(audio_data):
    """
    Normalize audio data to consistent [samples] numpy array format.
    Handles PyTorch tensors, numpy arrays, and various dimension formats.

    Args:
        audio_data: Audio in various formats:
            - PyTorch tensor: [batch, channels, samples], [channels, samples], or [samples]
            - Numpy array: [channels, samples] or [samples]

    Returns:
        Numpy array in [samples] format (mono) ready for soundfile

    Examples:
        >>> tensor_3d = torch.randn(1, 1, 48000)  # [batch, channels, samples]
        >>> result = normalize_audio_tensor(tensor_3d)
        >>> result.shape
        (48000,)
    """
    # Handle PyTorch tensors
    if isinstance(audio_data, torch.Tensor):
        logger.debug(f"Tensor detected: shape={audio_data.shape}, device={audio_data.device}")

        # Remove batch dimension if present
        if audio_data.dim() == 3:
            if audio_data.size(0) == 1:
                audio_data = audio_data.squeeze(0)  # [1, C, S] → [C, S]
                logger.debug(f"Removed batch dimension: shape={audio_data.shape}")
            else:
                audio_data = audio_data[0]  # [B, C, S] → [C, S] (take first)
                logger.debug(f"Extracted first from batch: shape={audio_data.shape}")

        # Add channel dimension if missing
        elif audio_data.dim() == 1:
            audio_data = audio_data.unsqueeze(0)  # [S] → [1, S]
            logger.debug(f"Added channel dimension: shape={audio_data.shape}")

        # Convert to CPU and numpy
        audio_np = audio_data.cpu().numpy()
        logger.debug(f"Converted to numpy: shape={audio_np.shape}")

    # Handle numpy arrays
    elif isinstance(audio_data, np.ndarray):
        audio_np = audio_data
        logger.debug(f"Numpy array detected: shape={audio_np.shape}")

    else:
        raise TypeError(f"Unsupported audio data type: {type(audio_data)}")

    # Convert to mono [samples] format for soundfile
    if audio_np.ndim == 2:
        # [channels, samples] → [samples] (take first channel or average)
        if audio_np.shape[0] == 1:
            audio_np = audio_np[0]  # Mono: take first channel
            logger.debug(f"Extracted mono channel: shape={audio_np.shape}")
        else:
            # Stereo/multi-channel: average channels
            audio_np = np.mean(audio_np, axis=0)
            logger.debug(f"Averaged {audio_np.shape[0]} channels to mono")
    elif audio_np.ndim == 1:
        # Already [samples] - perfect
        pass
    else:
        raise ValueError(f"Unexpected audio array dimensions: {audio_np.shape}")

    # Clip to valid range [-1.0, 1.0] to prevent distortion
    audio_np = np.clip(audio_np, -1.0, 1.0)

    logger.debug(f"Final normalized audio: shape={audio_np.shape}, dtype={audio_np.dtype}")
    return audio_np


def audio_to_wav_base64(audio_data, sample_rate: int = 24000) -> str:
    """
    Convert audio data to base64-encoded WAV file.

    Args:
        audio_data: PyTorch tensor or numpy array
        sample_rate: Audio sample rate

    Returns:
        Base64-encoded WAV file as string

    Example:
        >>> audio = torch.randn(1, 48000)
        >>> base64_wav = audio_to_wav_base64(audio, 24000)
        >>> len(base64_wav) > 0
        True
    """
    # Normalize audio format
    audio_np = normalize_audio_tensor(audio_data)

    # Write to WAV buffer
    wav_buffer = io.BytesIO()
    sf.write(wav_buffer, audio_np, sample_rate, format='WAV')
    wav_buffer.seek(0)

    # Encode to base64
    wav_base64 = base64.b64encode(wav_buffer.read()).decode('utf-8')

    logger.info(f"Converted audio to base64 WAV: {len(wav_base64)} bytes")
    return wav_base64


def generate_mock_audio(duration: float = 1.0, frequency: int = 440, sample_rate: int = 24000) -> np.ndarray:
    """
    Generate simple sine wave for development/testing.

    Args:
        duration: Duration in seconds
        frequency: Frequency in Hz (default A4 = 440Hz)
        sample_rate: Sample rate in Hz

    Returns:
        Numpy array of audio samples

    Example:
        >>> mock_audio = generate_mock_audio(1.0, 440, 24000)
        >>> mock_audio.shape
        (24000,)
    """
    t = np.linspace(0, duration, int(sample_rate * duration))
    audio_data = 0.5 * np.sin(2 * np.pi * frequency * t)

    logger.info(f"Generated mock audio: {duration}s at {frequency}Hz")
    return audio_data
```

**Verification**:
```python
import torch
from utils.audio_processing import normalize_audio_tensor, audio_to_wav_base64

# Test tensor normalization
tensor = torch.randn(1, 1, 48000)
normalized = normalize_audio_tensor(tensor)
print(f"Input: {tensor.shape} → Output: {normalized.shape}")

# Test base64 encoding
base64_wav = audio_to_wav_base64(normalized, 24000)
print(f"Base64 length: {len(base64_wav)}")
```

---

#### ✅ Task 1.3: Update Request Model

**File**: `models/requests.py`

**Add multi-speaker and force_audio_gen parameters**:

```python
"""
Request models for Higgs Audio API endpoints
"""

from pydantic import BaseModel
from typing import Optional
from enum import Enum


class MultiSpeakerMode(str, Enum):
    """Multi-speaker generation modes"""
    NONE = "none"
    SYSTEM_CONTEXT = "system_context"
    CONVERSATION = "conversation"


class TTSRequest(BaseModel):
    """Request model for TTS generation"""
    text: str
    voiceId: str = "belinda"
    temperature: float = 0.3
    topP: float = 0.95
    topK: int = 50
    maxNewTokens: int = 2048
    sceneDescription: str = "Audio is recorded from a quiet room."
    profileDescription: Optional[str] = None
    emotion: Optional[str] = None

    # Phase 5.2: Experimental parameters
    seed: Optional[int] = None
    rasWinLen: Optional[int] = 7
    rasWinMaxNumRepeat: Optional[int] = 2

    # NEW: ChatML fixes
    forceAudioGen: Optional[bool] = False  # Force audio generation

    # NEW: Multi-speaker support
    multiSpeakerMode: MultiSpeakerMode = MultiSpeakerMode.NONE
    secondSpeakerVoiceId: Optional[str] = None
    secondSpeakerTranscript: Optional[str] = None
```

---

#### ✅ Task 1.4: Update TTS Service with ChatML Builder

**File**: `services/tts_service.py`

**Key changes**:
- Import and use `chatml_builder`
- Use SDK objects (not dicts)
- Load and encode audio to base64

**Updated generation method**:

```python
"""
TTS generation service
Handles TTS generation with Higgs Audio or mock audio
"""

import logging
import random
from pathlib import Path
from typing import Tuple, Optional

from services.chatml_builder import (
    build_single_speaker_chatml,
    build_multi_speaker_chatml,
    load_and_encode_audio,
    prepare_generation_params,
    MultiSpeakerMode
)
from utils.audio_processing import (
    normalize_audio_tensor,
    audio_to_wav_base64,
    generate_mock_audio
)
from utils.emotion_parser import (
    parse_emotion_tags,
    emotion_to_scene_description
)

logger = logging.getLogger(__name__)


class TTSService:
    """Service for TTS audio generation"""

    def __init__(self, engine_service, voice_service):
        self.engine_service = engine_service
        self.voice_service = voice_service

    def generate(
        self,
        text: str,
        voice_id: str,
        scene_description: str,
        profile_description: Optional[str],
        temperature: float,
        top_p: float,
        top_k: int,
        max_new_tokens: int,
        seed: Optional[int],
        emotion: Optional[str],
        ras_win_len: Optional[int],
        ras_max_num_repeat: Optional[int],
        force_audio_gen: bool,
        multi_speaker_mode: MultiSpeakerMode,
        second_speaker_voice_id: Optional[str],
        second_speaker_transcript: Optional[str]
    ) -> Tuple[str, float, int, Optional[str], int, bool]:
        """
        Generate TTS audio with proper ChatML construction.

        Returns:
            Tuple of (audio_base64, duration, sample_rate, emotion, seed, voice_not_found)
        """
        # Parse emotion tags from text
        clean_text, parsed_emotion = parse_emotion_tags(text)
        emotion = emotion or parsed_emotion

        # Merge emotion into scene description
        if emotion:
            emotion_desc = emotion_to_scene_description(emotion)
            scene_description = f"{scene_description} {emotion_desc}"
            logger.info(f"Applying emotion: {emotion}")

        # Generate seed if not provided
        actual_seed = seed if seed is not None else random.randint(0, 2147483647)

        # Check production vs development mode
        if not self.engine_service.is_production_mode():
            return self._generate_mock_audio(voice_id, actual_seed, emotion)

        # Production mode: Use real Higgs Audio with proper ChatML
        return self._generate_production_audio(
            clean_text=clean_text,
            voice_id=voice_id,
            scene_description=scene_description,
            profile_description=profile_description,
            temperature=temperature,
            top_p=top_p,
            top_k=top_k,
            max_new_tokens=max_new_tokens,
            actual_seed=actual_seed,
            emotion=emotion,
            ras_win_len=ras_win_len,
            ras_max_num_repeat=ras_max_num_repeat,
            force_audio_gen=force_audio_gen,
            multi_speaker_mode=multi_speaker_mode,
            second_speaker_voice_id=second_speaker_voice_id,
            second_speaker_transcript=second_speaker_transcript
        )

    def _generate_production_audio(
        self,
        clean_text: str,
        voice_id: str,
        scene_description: str,
        profile_description: Optional[str],
        temperature: float,
        top_p: float,
        top_k: int,
        max_new_tokens: int,
        actual_seed: int,
        emotion: Optional[str],
        ras_win_len: Optional[int],
        ras_max_num_repeat: int,
        force_audio_gen: bool,
        multi_speaker_mode: MultiSpeakerMode,
        second_speaker_voice_id: Optional[str],
        second_speaker_transcript: Optional[str]
    ) -> Tuple[str, float, int, Optional[str], int, bool]:
        """Generate production audio with proper ChatML construction"""

        logger.info(f"✓ Using Higgs Audio engine for TTS generation")

        voice_found = self.voice_service.voice_exists(voice_id)

        # Build ChatML using proper SDK objects
        if multi_speaker_mode != MultiSpeakerMode.NONE:
            chat_ml_sample = self._build_multi_speaker_chatml(
                clean_text, voice_id, scene_description,
                multi_speaker_mode, second_speaker_voice_id, second_speaker_transcript
            )
        else:
            chat_ml_sample = self._build_single_speaker_chatml(
                clean_text, voice_id, scene_description, profile_description
            )

        # Prepare generation parameters (includes stop_strings!)
        gen_params = prepare_generation_params(
            chat_sample=chat_ml_sample,
            max_new_tokens=max_new_tokens,
            temperature=temperature,
            top_p=top_p,
            top_k=top_k,
            seed=actual_seed,
            force_audio_gen=force_audio_gen,
            ras_win_len=ras_win_len,
            ras_max_num_repeat=ras_max_num_repeat
        )

        # Generate with Higgs Audio
        engine = self.engine_service.get_engine()
        response = engine.generate(**gen_params)

        # Extract and normalize audio
        audio_data, sample_rate = self._extract_audio_from_response(response)
        audio_np = normalize_audio_tensor(audio_data)
        audio_base64 = audio_to_wav_base64(audio_np, sample_rate)

        # Calculate duration
        duration = len(audio_np) / sample_rate

        logger.info(f"✓ Generated {duration:.2f}s of audio using Higgs Audio")

        return (audio_base64, duration, sample_rate, emotion, actual_seed, not voice_found)

    def _build_single_speaker_chatml(
        self,
        clean_text: str,
        voice_id: str,
        scene_description: str,
        profile_description: Optional[str]
    ):
        """Build single-speaker ChatML with proper SDK objects"""

        voice_info = self.voice_service.get_voice(voice_id)

        # Check if voice has reference audio
        if voice_info and not voice_info.get("is_builtin", False):
            audio_path = Path(voice_info.get("audio_path", ""))

            if audio_path.exists():
                # Load and encode reference audio to base64
                audio_base64 = load_and_encode_audio(audio_path)
                ref_transcript = voice_info.get("transcript", "")

                # Build ChatML with reference audio
                return build_single_speaker_chatml(
                    text=clean_text,
                    system_prompt=scene_description,
                    reference_audio_base64=audio_base64,
                    reference_transcript=ref_transcript
                )

        # Fallback: No reference audio
        # Use profile description if provided
        if profile_description:
            from utils.emotion_parser import build_system_message_with_profile
            system_prompt = build_system_message_with_profile(
                scene_description, profile_description
            )
        else:
            system_prompt = scene_description

        return build_single_speaker_chatml(
            text=clean_text,
            system_prompt=system_prompt
        )

    def _build_multi_speaker_chatml(
        self,
        clean_text: str,
        voice_id: str,
        scene_description: str,
        mode: MultiSpeakerMode,
        second_speaker_voice_id: Optional[str],
        second_speaker_transcript: Optional[str]
    ):
        """Build multi-speaker ChatML with proper SDK objects"""

        # Load speaker 0 audio
        voice0 = self.voice_service.get_voice(voice_id)
        audio0_path = Path(voice0.get("audio_path", ""))
        audio0_base64 = load_and_encode_audio(audio0_path) if audio0_path.exists() else None
        transcript0 = voice0.get("transcript", "")

        # Load speaker 1 audio
        audio1_base64 = None
        transcript1 = second_speaker_transcript or ""

        if second_speaker_voice_id:
            voice1 = self.voice_service.get_voice(second_speaker_voice_id)
            if voice1:
                audio1_path = Path(voice1.get("audio_path", ""))
                if audio1_path.exists():
                    audio1_base64 = load_and_encode_audio(audio1_path)
                    transcript1 = voice1.get("transcript", transcript1)

        if not audio0_base64:
            raise ValueError("Primary speaker audio not found")

        # Build multi-speaker ChatML
        return build_multi_speaker_chatml(
            text=clean_text,
            system_prompt=scene_description,
            speaker0_audio_base64=audio0_base64,
            speaker0_transcript=transcript0,
            speaker1_audio_base64=audio1_base64,
            speaker1_transcript=transcript1,
            mode=mode
        )

    def _generate_mock_audio(
        self,
        voice_id: str,
        seed: int,
        emotion: Optional[str]
    ) -> Tuple[str, float, int, Optional[str], int, bool]:
        """Generate mock audio for development mode"""

        logger.warning("⚠ Using development mode - returning mock audio (sine wave)")

        audio_data = generate_mock_audio(duration=1.0, frequency=440, sample_rate=24000)
        audio_base64 = audio_to_wav_base64(audio_data, sample_rate=24000)

        return (audio_base64, 1.0, 24000, emotion, seed, False)

    def _extract_audio_from_response(self, response):
        """Extract audio data from Higgs Audio response"""

        if hasattr(response, 'audio'):
            audio_data = response.audio
            sample_rate = getattr(response, 'sampling_rate', 24000)
        elif isinstance(response, tuple):
            audio_data = response[0]
            sample_rate = response[1] if len(response) > 1 else 24000
        else:
            audio_data = response
            sample_rate = 24000

        return audio_data, sample_rate
```

---

### **PHASE 2: Modular Architecture** (2-3 hours)

(Continue with remaining tasks from original TODO - config.py, models, services, etc.)

**Reference the complete implementation in HIGGS_API_REFACTORING_TODO.md sections for**:
- Task 2.1: config.py
- Task 2.2: utils/logging_config.py
- Task 2.3: utils/emotion_parser.py
- Task 3.1-3.2: models/requests.py and responses.py
- Task 4.2: services/voice_service.py
- Task 4.1: services/engine_service.py
- Task 5.1-5.3: routes/health.py, tts.py, voice.py
- Task 6.1: Main orchestrator

---

### **PHASE 3: Testing** (1 hour)

#### ✅ Test 1: ChatML Object Types
```python
def test_chatml_uses_sdk_objects():
    """Verify ChatML uses proper SDK objects"""
    from services.chatml_builder import build_single_speaker_chatml
    from boson_multimodal.data_types import ChatMLSample, Message

    chat_sample = build_single_speaker_chatml(
        text="Hello world",
        system_prompt="Generate audio"
    )

    assert isinstance(chat_sample, ChatMLSample)
    assert all(isinstance(m, Message) for m in chat_sample.messages)
    print("✓ ChatML uses SDK objects")
```

#### ✅ Test 2: Base64 Audio Encoding
```python
def test_audio_base64_encoding():
    """Verify audio is base64-encoded, not file paths"""
    from services.chatml_builder import load_and_encode_audio
    from pathlib import Path

    # Create test audio
    # ... create test_voice.wav ...

    audio_base64 = load_and_encode_audio(Path("test_voice.wav"))

    assert isinstance(audio_base64, str)
    assert len(audio_base64) > 0
    # Verify it's actually base64
    import base64
    decoded = base64.b64decode(audio_base64)
    assert len(decoded) > 0
    print("✓ Audio properly base64-encoded")
```

#### ✅ Test 3: Message Role Sequence
```python
def test_message_role_sequence():
    """Verify correct message role sequence"""
    from services.chatml_builder import build_single_speaker_chatml

    chat_sample = build_single_speaker_chatml(
        text="Target text",
        system_prompt="System prompt",
        reference_audio_base64="base64data",
        reference_transcript="Reference transcript"
    )

    roles = [m.role for m in chat_sample.messages]
    expected = ["system", "system", "assistant", "user"]
    assert roles == expected, f"Expected {expected}, got {roles}"
    print("✓ Message roles in correct sequence")
```

#### ✅ Test 4: Stop Strings Included
```python
def test_stop_strings_included():
    """Verify stop strings are always included"""
    from services.chatml_builder import prepare_generation_params, build_single_speaker_chatml

    chat_sample = build_single_speaker_chatml("Test", "System")
    params = prepare_generation_params(chat_sample)

    assert "stop_strings" in params
    assert "<|end_of_text|>" in params["stop_strings"]
    assert "<|eot_id|>" in params["stop_strings"]
    print("✓ Stop strings included")
```

#### ✅ Test 5: End-to-End Generation
```python
def test_e2e_generation():
    """Test full generation pipeline"""
    import requests

    response = requests.post("http://localhost:8000/generate", json={
        "text": "Hello, this is a test.",
        "voiceId": "belinda",
        "temperature": 0.3
    })

    assert response.status_code == 200
    data = response.json()
    assert "audioBase64" in data
    assert data["durationSeconds"] > 0
    print("✓ End-to-end generation successful")
```

---

## 📋 Complete Implementation Checklist

### Phase 0: Prerequisites ✅
- [ ] Backup current implementation
- [ ] Update requirements.txt (add torch)
- [ ] Create directory structure
- [ ] Install dependencies

### Phase 1: ChatML Critical Fixes ⚠️
- [ ] Create `services/chatml_builder.py` with SDK objects
- [ ] Create `utils/audio_processing.py` with base64 encoding
- [ ] Update `models/requests.py` (add forceAudioGen, multi-speaker)
- [ ] Update `services/tts_service.py` to use chatml_builder
- [ ] Test ChatML object types
- [ ] Test base64 encoding
- [ ] Test message role sequence
- [ ] Test stop strings inclusion
- [ ] Test end-to-end generation

### Phase 2: Modular Architecture 📁
- [ ] Create `config.py`
- [ ] Create `utils/logging_config.py`
- [ ] Create `utils/emotion_parser.py`
- [ ] Create `models/responses.py`
- [ ] Create `services/engine_service.py`
- [ ] Create `services/voice_service.py`
- [ ] Create `routes/health.py`
- [ ] Create `routes/tts.py`
- [ ] Create `routes/voice.py`
- [ ] Create new `higgs_audio_api.py` orchestrator

### Phase 3: Testing & Validation ✅
- [ ] Run all unit tests
- [ ] Test with Unity client
- [ ] Compare voice quality before/after
- [ ] Verify no regressions
- [ ] Test multi-speaker mode
- [ ] Test tensor normalization

---

## 🎯 Success Criteria

✅ **All tests pass**
✅ **No regression** - Unity client works identically or better
✅ **ChatML uses SDK objects** - No plain dicts
✅ **Audio is base64-encoded** - No file paths in ChatML
✅ **Stop strings included** - Every generation has stop_strings
✅ **Better voice quality** - Reference audio properly utilized
✅ **Multi-speaker works** - Can do 2-speaker conversations
✅ **Tensor handling works** - No audio distortion
✅ **Code is maintainable** - Modular structure

---

## 📚 Quick Reference

### Correct ChatML Pattern (Single Speaker)
```python
from boson_multimodal.data_types import ChatMLSample, Message, AudioContent
from services.chatml_builder import load_and_encode_audio

# Load and encode audio
audio_base64 = load_and_encode_audio(Path("voice.wav"))

# Build ChatML with SDK objects
messages = [
    Message(role="system", content="Generate audio"),
    Message(role="system", content="Reference transcript"),  # ← SYSTEM role!
    Message(role="assistant", content=[
        AudioContent(raw_audio=audio_base64, audio_url="")  # ← Base64!
    ]),
    Message(role="user", content="Text to synthesize")
]
chat_sample = ChatMLSample(messages=messages)

# Generate with all parameters
output = engine.generate(
    chat_ml_sample=chat_sample,
    max_new_tokens=2048,
    temperature=0.8,
    top_p=0.6,
    top_k=80 if top_k > 0 else None,  # ← Validated!
    stop_strings=["<|end_of_text|>", "<|eot_id|>"],  # ← CRITICAL!
    force_audio_gen=False,
    ras_win_len=7,
    ras_win_max_num_repeat=2,
    seed=seed
)
```

### Wrong Pattern (Your Current API)
```python
# ❌ WRONG: Plain dicts
chat_ml_sample = {
    "messages": [
        {"role": "system", "content": "Generate audio"},
        {"role": "user", "content": "Reference transcript"},  # ❌ Wrong role!
        {"role": "assistant", "content": {"audio_url": str(path)}}  # ❌ File path!
    ]
}

# ❌ WRONG: Missing stop_strings
output = engine.generate(chat_ml_sample=chat_ml_sample)
```

---

## 🚀 Next Steps

**For immediate improvements** (2-3 hours):
1. Implement Phase 1 (ChatML Critical Fixes)
2. Test with Unity client
3. Verify voice quality improvements

**For complete refactoring** (6-8 hours):
1. Implement Phase 1 (ChatML fixes)
2. Implement Phase 2 (Modular architecture)
3. Comprehensive testing
4. Deploy and monitor

**Document Version**: 2.0 (Complete & Combined)
**Last Updated**: 2025
**Next Review**: After Phase 1 completion
