# Higgs Audio ChatML & Parameter Handling - Deep Analysis

**Analysis Date**: 2025
**Purpose**: Compare TTS-Audio-Suite implementation vs AhBearStudios API implementation
**Focus**: ChatML construction, parameter handling, and refactoring recommendations

---

## 📋 Executive Summary

**Key Finding**: Your current API (`higgs_audio_api.py`) has **critical ChatML construction issues** that deviate from Higgs Audio's expected format. The TTS-Audio-Suite implementation follows the official Higgs Audio SDK patterns correctly.

**Impact**:
- ❌ Reference audio may not be properly utilized
- ❌ Voice cloning quality may be degraded
- ❌ Multi-speaker capabilities are limited
- ❌ Missing important generation parameters

**Recommendation**: Refactor to match TTS-Audio-Suite's proven ChatML patterns.

---

## 🔍 Detailed Comparison

### **1. ChatML Message Object Types**

#### ✅ TTS-Audio-Suite (CORRECT)
```python
from boson_multimodal.data_types import ChatMLSample, Message, AudioContent

# Use proper SDK objects
messages = []
messages.append(Message(role="system", content=system_prompt))
audio_content = AudioContent(raw_audio=audio_base64, audio_url="")
messages.append(Message(role="assistant", content=[audio_content]))

# Create ChatML sample
chat_sample = ChatMLSample(messages=messages)
```

**Location**: `higgs_audio.py:531-585`

**Why this works**:
- Uses official Higgs Audio SDK classes
- `AudioContent` properly encapsulates audio data
- `ChatMLSample` validates message structure
- Type-safe and validated by SDK

---

#### ❌ Your API (INCORRECT)
```python
# Uses plain Python dicts
chat_ml_sample = {
    "messages": [
        {"role": "system", "content": system_content},
        {"role": "system", "content": {"audio_url": str(audio_path)}},  # Wrong format!
        {"role": "user", "content": clean_text}
    ]
}
```

**Location**: Your `higgs_audio_api.py:~520-570`

**Problems**:
- ❌ Plain dicts instead of SDK objects
- ❌ No validation of message structure
- ❌ Higgs Audio engine expects `ChatMLSample` object, not dict
- ❌ Audio format is wrong (see below)

---

### **2. Reference Audio Format**

#### ✅ TTS-Audio-Suite (CORRECT)
```python
# Convert audio to base64
audio_base64 = self._audio_to_base64(reference_audio)

# Wrap in AudioContent object with base64 data
audio_content = AudioContent(
    raw_audio=audio_base64,  # Base64 string
    audio_url=""             # Empty string (not using URL)
)

# Add to messages as list of content
messages.append(Message(role="assistant", content=[audio_content]))
```

**Location**: `higgs_audio.py:564-573`

**Why this works**:
- Higgs Audio expects base64-encoded audio in `raw_audio` field
- `AudioContent` object properly wraps the audio data
- Audio is embedded directly in the message (no file I/O during generation)

---

#### ❌ Your API (INCORRECT)
```python
# Uses file path instead of base64
chat_ml_sample = {
    "messages": [
        {"role": "system", "content": {"audio_url": str(audio_path)}},  # File path
    ]
}
```

**Location**: Your `higgs_audio_api.py:~550`

**Problems**:
- ❌ Uses file paths instead of base64-encoded audio
- ❌ No `AudioContent` wrapper
- ❌ Higgs Audio may not find the file during generation
- ❌ File I/O overhead during generation
- ❌ Doesn't work with in-memory audio

---

### **3. Reference Text Placement**

#### ✅ TTS-Audio-Suite (CORRECT)

**Pattern**: Reference text in **separate message BEFORE audio**

```python
# Reference text goes in system message
if text_for_cloning:
    messages.append(Message(role="system", content=text_for_cloning))

# Audio goes in assistant message (separate)
audio_content = AudioContent(raw_audio=audio_base64, audio_url="")
messages.append(Message(role="assistant", content=[audio_content]))

# User text
messages.append(Message(role="user", content=chunk_text))
```

**Location**: `higgs_audio.py:567-582`

**Message sequence**:
```
1. System: "Generate audio following instruction."
2. System: "This is the reference transcript."    ← Reference text
3. Assistant: [AudioContent with base64]           ← Reference audio
4. User: "Text to synthesize"                      ← Target text
```

**Why this works**:
- Follows Higgs Audio's expected conversation pattern
- Reference text provides context for voice cloning
- Assistant message shows the model what voice to use
- User message is what needs to be synthesized

---

#### ❌ Your API (INCORRECT)

**Pattern**: Reference text in **user message** (wrong role)

```python
chat_ml_sample = {
    "messages": [
        {"role": "system", "content": scene_description},
        {"role": "user", "content": ref_transcript},      # Wrong! Should be system
        {"role": "assistant", "content": {"audio_url": str(audio_path)}},
        {"role": "user", "content": clean_text}
    ]
}
```

**Location**: Your `higgs_audio_api.py:~560-567`

**Problems**:
- ❌ Reference transcript in `user` role instead of `system`
- ❌ Breaks the conversational flow Higgs Audio expects
- ❌ Model may treat reference text as text to synthesize
- ❌ Confuses voice cloning context

---

### **4. Multi-Speaker Message Structure**

#### ✅ TTS-Audio-Suite (CORRECT)

**Two distinct modes properly implemented:**

##### **System Context Mode** (use_system_context=True)
```python
messages = [
    Message(role="system", content="Generate audio following instruction."),
    # Speaker 0
    Message(role="system", content="SPEAKER0 reference: <text>"),
    Message(role="system", content=[AudioContent(raw_audio=speaker0_base64)]),
    # Speaker 1
    Message(role="system", content="SPEAKER1 reference: <text>"),
    Message(role="system", content=[AudioContent(raw_audio=speaker1_base64)]),
    # Target text with [SPEAKER0] and [SPEAKER1] tags
    Message(role="user", content="[SPEAKER0] Hello! [SPEAKER1] Hi there!")
]
```

**Location**: `higgs_audio.py:411-433`

**When to use**: Multi-speaker conversations where both speakers are known upfront

---

##### **Conversation Mode** (use_system_context=False)
```python
messages = [
    Message(role="system", content="Generate audio following instruction."),
    # Speaker 0 as assistant
    Message(role="system", content="<speaker0_text>"),
    Message(role="assistant", content=[AudioContent(raw_audio=speaker0_base64)]),
    # Speaker 1 as assistant
    Message(role="system", content="<speaker1_text>"),
    Message(role="assistant", content=[AudioContent(raw_audio=speaker1_base64)]),
    # Target text
    Message(role="user", content="[SPEAKER0] Hello! [SPEAKER1] Hi there!")
]
```

**Location**: `higgs_audio.py:435-456`

**When to use**: Dialogue scenarios where speakers alternate

---

#### ❌ Your API (LIMITED)

**Only one mode with boolean flag:**

```python
if request.refAudioInSystemMessage:
    # Put ref audio in system
    chat_ml_sample = {
        "messages": [
            {"role": "system", "content": system_content},
            {"role": "system", "content": {"audio_url": str(audio_path)}},
            {"role": "user", "content": clean_text}
        ]
    }
else:
    # Standard mode
    chat_ml_sample = {
        "messages": [
            {"role": "system", "content": scene_description},
            {"role": "user", "content": ref_transcript},
            {"role": "assistant", "content": {"audio_url": str(audio_path)}},
            {"role": "user", "content": clean_text}
        ]
    }
```

**Location**: Your `higgs_audio_api.py:~520-567`

**Problems**:
- ❌ No true multi-speaker support
- ❌ No way to specify multiple reference audios
- ❌ `refAudioInSystemMessage` doesn't match Higgs Audio's expected patterns
- ❌ Missing SPEAKER0/SPEAKER1 labeling

---

### **5. Generation Parameters**

#### ✅ TTS-Audio-Suite (COMPREHENSIVE)

```python
output = self.engine.generate(
    chat_ml_sample=chat_sample,           # ✓ Proper ChatML object
    max_new_tokens=max_new_tokens,        # ✓ Token limit
    temperature=temperature,               # ✓ Sampling temperature
    top_p=top_p,                          # ✓ Nucleus sampling
    top_k=top_k if top_k > 0 else None,   # ✓ Top-k sampling (with validation)
    stop_strings=["<|end_of_text|>", "<|eot_id|>"],  # ✓ Stop tokens
    force_audio_gen=force_audio_gen,      # ✓ Force audio generation
    ras_win_len=ras_win_len,              # ✓ RAS window length
    ras_win_max_num_repeat=ras_max_num_repeat,  # ✓ RAS repeat limit
    seed=seed                             # ✓ Reproducibility
)
```

**Location**: `higgs_audio.py:591-602`

**Parameters included**:
- ✅ 9 parameters total
- ✅ `stop_strings` to prevent runaway generation
- ✅ `top_k` validation (None if <= 0)
- ✅ RAS (Repetition-Aware Sampling) parameters
- ✅ `force_audio_gen` flag

---

#### ❌ Your API (MISSING PARAMETERS)

```python
response = higgs_engine.generate(**gen_params)

# gen_params contains:
gen_params = {
    "chat_ml_sample": chat_ml_sample,     # ✓ (but wrong format)
    "max_new_tokens": request.maxNewTokens,
    "temperature": request.temperature,
    "top_p": request.topP,
    "top_k": request.topK,
    "seed": actual_seed
}

# Conditional RAS params
if request.rasWinLen is not None and request.rasWinLen > 0:
    gen_params["ras_win_len"] = request.rasWinLen
    gen_params["ras_win_max_num_repeat"] = request.rasWinMaxNumRepeat
```

**Location**: Your `higgs_audio_api.py:~580-620`

**Missing parameters**:
- ❌ `stop_strings` - No termination tokens (may generate too much)
- ❌ `force_audio_gen` - No way to force audio output
- ❌ `top_k` validation - May pass invalid values to engine
- ⚠️ RAS handling is conditional but not validated

---

### **6. Profile Description Handling**

#### 🟡 Your API (CUSTOM FEATURE)

```python
def build_system_message_with_profile(scene_description: str, profile_description: Optional[str]) -> str:
    """Build system message with profile description"""
    if profile_description:
        return (
            f"Generate audio following instruction.\n\n"
            f"<|scene_desc_start|>\n"
            f"{scene_description}\n\n"
            f"SPEAKER0: {profile_description}\n"
            f"<|scene_desc_end|>"
        )
    else:
        return scene_description
```

**Location**: Your `higgs_audio_api.py:~214-235`

**Analysis**:
- ✅ Good idea - provides text-based voice guidance
- ⚠️ Custom format (not in TTS-Audio-Suite)
- ⚠️ May conflict with reference audio
- ⚠️ Uses `SPEAKER0` tag without actual multi-speaker setup
- 🤔 Unclear if Higgs Audio respects this format

**Recommendation**: Keep this feature BUT:
1. Only use when NO reference audio is provided
2. Validate it doesn't interfere with reference audio
3. Test if Higgs Audio actually uses this information

---

#### ✅ TTS-Audio-Suite (REFERENCE AUDIO ONLY)

```python
# No profile description feature
# Relies entirely on reference audio for voice characteristics
```

**Analysis**:
- ✅ Proven to work with Higgs Audio
- ✅ Reference audio is the "ground truth" for voice
- ✅ Simpler, more predictable

---

## 🚨 Critical Issues in Your API

### **Issue 1: Dict vs ChatMLSample**

**Problem**: Passing plain dict instead of `ChatMLSample` object

**Current code**:
```python
chat_ml_sample = {"messages": [...]}  # Plain dict
response = higgs_engine.generate(chat_ml_sample=chat_ml_sample)
```

**Should be**:
```python
from boson_multimodal.data_types import ChatMLSample, Message

messages = [...]  # List of Message objects
chat_ml_sample = ChatMLSample(messages=messages)  # Proper object
response = higgs_engine.generate(chat_ml_sample=chat_ml_sample)
```

**Impact**:
- May work due to duck typing, but fragile
- No validation of message structure
- May break with SDK updates
- Harder to debug issues

---

### **Issue 2: File Paths vs Base64 Audio**

**Problem**: Using `audio_url` with file paths instead of `raw_audio` with base64

**Current code**:
```python
{"role": "system", "content": {"audio_url": str(audio_path)}}
```

**Should be**:
```python
# Convert audio file to base64
import base64
import soundfile as sf

audio_data, sample_rate = sf.read(audio_path)
buffer = io.BytesIO()
sf.write(buffer, audio_data, sample_rate, format='WAV')
audio_base64 = base64.b64encode(buffer.getvalue()).decode('utf-8')

# Use base64 in AudioContent
audio_content = AudioContent(raw_audio=audio_base64, audio_url="")
messages.append(Message(role="assistant", content=[audio_content]))
```

**Impact**:
- Reference audio may not be loaded correctly
- Voice cloning may fail silently
- File I/O overhead during generation

---

### **Issue 3: Wrong Message Roles**

**Problem**: Reference transcript in `user` role instead of `system`

**Current code**:
```python
{"role": "user", "content": ref_transcript},      # Wrong role!
{"role": "assistant", "content": {"audio_url": ...}},
{"role": "user", "content": clean_text}
```

**Should be**:
```python
Message(role="system", content=ref_transcript),   # System role
Message(role="assistant", content=[audio_content]),
Message(role="user", content=clean_text)
```

**Impact**:
- Breaks expected conversation flow
- Model may synthesize reference transcript
- Voice cloning context is lost

---

### **Issue 4: Missing Stop Strings**

**Problem**: No termination tokens specified

**Current code**:
```python
gen_params = {
    # ... other params
}
# No stop_strings!
```

**Should be**:
```python
output = self.engine.generate(
    chat_ml_sample=chat_sample,
    # ... other params
    stop_strings=["<|end_of_text|>", "<|eot_id|>"]  # Required!
)
```

**Impact**:
- Generation may not stop properly
- May generate extra/garbled audio
- Wastes computation time

---

### **Issue 5: Limited Multi-Speaker Support**

**Problem**: Only single reference audio, no true multi-speaker

**Current limitation**:
- Can't specify SPEAKER0 and SPEAKER1 separately
- No system context vs conversation mode distinction
- Boolean flag instead of proper mode enum

**Should support**:
```python
# System context mode for known speakers
generate_multi_speaker(
    text="[SPEAKER0] Hello [SPEAKER1] Hi there",
    speaker0_audio=audio1,
    speaker0_text="Reference for speaker 1",
    speaker1_audio=audio2,
    speaker1_text="Reference for speaker 2",
    mode="system_context"  # or "conversation"
)
```

**Impact**:
- Can't do true multi-speaker conversations
- Missing key Higgs Audio capability

---

## 📊 Parameter Comparison Table

| Parameter | TTS-Audio-Suite | Your API | Issue |
|-----------|----------------|----------|-------|
| `chat_ml_sample` | ✅ `ChatMLSample` object | ❌ Plain dict | Type safety |
| `max_new_tokens` | ✅ Passed | ✅ Passed | ✓ OK |
| `temperature` | ✅ Passed | ✅ Passed | ✓ OK |
| `top_p` | ✅ Passed | ✅ Passed | ✓ OK |
| `top_k` | ✅ Validated (None if ≤0) | ⚠️ Not validated | May pass invalid |
| `stop_strings` | ✅ Always included | ❌ Missing | Critical |
| `force_audio_gen` | ✅ Passed | ❌ Missing | Optional |
| `ras_win_len` | ✅ Passed | ⚠️ Conditional | OK but limited |
| `ras_win_max_num_repeat` | ✅ Passed | ⚠️ Conditional | OK but limited |
| `seed` | ✅ Passed | ✅ Passed | ✓ OK |
| **Audio format** | ✅ Base64 in `AudioContent` | ❌ File paths | Critical |
| **Reference text role** | ✅ `system` role | ❌ `user` role | Critical |
| **Multi-speaker** | ✅ Two modes | ❌ Single mode | Limited |

---

## 🎯 Refactoring Recommendations

### **Priority 1: Critical - ChatML Construction** ⚠️

#### Recommendation 1.1: Use SDK Objects

**Change from**:
```python
chat_ml_sample = {
    "messages": [
        {"role": "system", "content": text},
        {"role": "user", "content": text}
    ]
}
```

**Change to**:
```python
from boson_multimodal.data_types import ChatMLSample, Message, AudioContent

messages = []
messages.append(Message(role="system", content=text))
messages.append(Message(role="user", content=text))
chat_ml_sample = ChatMLSample(messages=messages)
```

**Files to update**:
- `higgs_audio_api.py` (generation endpoint ~520-570)
- Any helper functions that build ChatML

**Testing**:
```python
# Verify type
assert isinstance(chat_ml_sample, ChatMLSample)
# Verify messages
assert all(isinstance(m, Message) for m in chat_ml_sample.messages)
```

---

#### Recommendation 1.2: Convert Audio to Base64

**Create new helper function**:

```python
def load_and_encode_audio(audio_path: Path) -> str:
    """
    Load audio file and encode to base64 for Higgs Audio ChatML.

    Args:
        audio_path: Path to WAV audio file

    Returns:
        Base64-encoded WAV audio string
    """
    import soundfile as sf
    import base64
    import io

    # Load audio
    audio_data, sample_rate = sf.read(str(audio_path))

    # Convert to WAV bytes
    buffer = io.BytesIO()
    sf.write(buffer, audio_data, sample_rate, format='WAV')
    buffer.seek(0)

    # Encode to base64
    audio_base64 = base64.b64encode(buffer.read()).decode('utf-8')

    return audio_base64
```

**Use in ChatML construction**:

```python
# Load and encode reference audio
if audio_path.exists():
    audio_base64 = load_and_encode_audio(audio_path)

    # Create AudioContent object
    audio_content = AudioContent(
        raw_audio=audio_base64,
        audio_url=""  # Empty when using raw_audio
    )

    # Add to messages
    if ref_transcript:
        messages.append(Message(role="system", content=ref_transcript))
    messages.append(Message(role="assistant", content=[audio_content]))
```

**Files to update**:
- `higgs_audio_api.py` (generation endpoint)
- Add to `utils/audio_processing.py` in refactored version

---

#### Recommendation 1.3: Fix Message Role Sequence

**Current (WRONG)**:
```python
messages = [
    Message(role="system", content=scene_description),
    Message(role="user", content=ref_transcript),      # WRONG!
    Message(role="assistant", content=[audio_content]),
    Message(role="user", content=clean_text)
]
```

**Corrected**:
```python
messages = [
    Message(role="system", content=scene_description),
    Message(role="system", content=ref_transcript),    # FIXED: system role
    Message(role="assistant", content=[audio_content]),
    Message(role="user", content=clean_text)
]
```

**Pattern to follow**:
```
1. System: Generation instructions
2. System: Reference transcript (what the reference audio says)
3. Assistant: Reference audio (the voice to clone)
4. User: Target text (what to synthesize)
```

---

### **Priority 2: High - Missing Parameters** 🔥

#### Recommendation 2.1: Add Stop Strings

**Update generation call**:

```python
# Always include stop strings
output = higgs_engine.generate(
    chat_ml_sample=chat_ml_sample,
    max_new_tokens=request.maxNewTokens,
    temperature=request.temperature,
    top_p=request.topP,
    top_k=request.topK,
    stop_strings=["<|end_of_text|>", "<|eot_id|>"],  # ADD THIS
    seed=actual_seed,
    # ... other params
)
```

**Why critical**: Prevents runaway generation and ensures clean audio termination

---

#### Recommendation 2.2: Validate top_k

**Update generation call**:

```python
# Validate top_k (None if invalid)
top_k_value = request.topK if request.topK > 0 else None

output = higgs_engine.generate(
    # ... other params
    top_k=top_k_value,  # Use validated value
    # ... other params
)
```

**Why important**: Higgs Audio expects `None` for disabled top_k, not 0 or negative

---

#### Recommendation 2.3: Add force_audio_gen Parameter

**Update request model**:

```python
class TTSRequest(BaseModel):
    # ... existing fields
    forceAudioGen: Optional[bool] = False  # ADD THIS
```

**Use in generation**:

```python
output = higgs_engine.generate(
    # ... other params
    force_audio_gen=request.forceAudioGen,  # ADD THIS
    # ... other params
)
```

**When to use**: Force audio generation even if model wants to generate text

---

### **Priority 3: Medium - Multi-Speaker Support** 🎭

#### Recommendation 3.1: Add Multi-Speaker Mode Enum

**Create new enum**:

```python
from enum import Enum

class MultiSpeakerMode(str, Enum):
    NONE = "none"  # Single speaker
    SYSTEM_CONTEXT = "system_context"  # Both speakers in system context
    CONVERSATION = "conversation"  # Speakers as conversation history
```

**Update request model**:

```python
class TTSRequest(BaseModel):
    # ... existing fields
    multiSpeakerMode: MultiSpeakerMode = MultiSpeakerMode.NONE  # ADD THIS
    secondSpeakerAudioId: Optional[str] = None  # ADD THIS
    secondSpeakerTranscript: Optional[str] = None  # ADD THIS
```

---

#### Recommendation 3.2: Implement Multi-Speaker ChatML

**Create helper function**:

```python
def build_multi_speaker_chatml(
    text: str,
    scene_description: str,
    speaker0_audio_base64: str,
    speaker0_transcript: str,
    speaker1_audio_base64: Optional[str],
    speaker1_transcript: Optional[str],
    mode: MultiSpeakerMode
) -> ChatMLSample:
    """
    Build ChatML for multi-speaker generation.

    Args:
        text: Text with [SPEAKER0] and [SPEAKER1] tags
        scene_description: Scene context
        speaker0_audio_base64: Primary speaker reference audio (base64)
        speaker0_transcript: Primary speaker reference transcript
        speaker1_audio_base64: Secondary speaker reference audio (base64)
        speaker1_transcript: Secondary speaker reference transcript
        mode: Multi-speaker mode (system_context or conversation)

    Returns:
        ChatMLSample object
    """
    from boson_multimodal.data_types import ChatMLSample, Message, AudioContent

    messages = []

    # Add system prompt
    messages.append(Message(role="system", content=f"Generate audio following instruction.\n\n{scene_description}"))

    if mode == MultiSpeakerMode.SYSTEM_CONTEXT:
        # System context mode: Both speakers in system messages
        # Speaker 0
        if speaker0_transcript:
            messages.append(Message(role="system", content=f"SPEAKER0 reference: {speaker0_transcript}"))
        audio0 = AudioContent(raw_audio=speaker0_audio_base64, audio_url="")
        messages.append(Message(role="system", content=[audio0]))

        # Speaker 1
        if speaker1_audio_base64:
            if speaker1_transcript:
                messages.append(Message(role="system", content=f"SPEAKER1 reference: {speaker1_transcript}"))
            audio1 = AudioContent(raw_audio=speaker1_audio_base64, audio_url="")
            messages.append(Message(role="system", content=[audio1]))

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

    # Add target text
    messages.append(Message(role="user", content=text))

    return ChatMLSample(messages=messages)
```

**Use in generation endpoint**:

```python
if request.multiSpeakerMode != MultiSpeakerMode.NONE:
    # Load both speaker audios
    speaker0_audio = load_and_encode_audio(...)
    speaker1_audio = load_and_encode_audio(...) if request.secondSpeakerAudioId else None

    # Build multi-speaker ChatML
    chat_ml_sample = build_multi_speaker_chatml(
        text=clean_text,
        scene_description=scene_description,
        speaker0_audio_base64=speaker0_audio,
        speaker0_transcript=ref_transcript,
        speaker1_audio_base64=speaker1_audio,
        speaker1_transcript=request.secondSpeakerTranscript or "",
        mode=request.multiSpeakerMode
    )
else:
    # Single speaker ChatML (existing logic)
    chat_ml_sample = build_single_speaker_chatml(...)
```

---

### **Priority 4: Low - Profile Description** 💡

#### Recommendation 4.1: Clarify Profile vs Reference Audio

**Current issue**: Profile description may conflict with reference audio

**Solution**: Use mutually exclusive logic

```python
if reference_audio_exists:
    # Use reference audio (high fidelity voice cloning)
    chat_ml_sample = build_chatml_with_reference_audio(...)
    logger.info("Using reference audio for voice cloning")
elif profile_description:
    # Use profile description (text-based guidance)
    system_content = build_system_message_with_profile(scene_description, profile_description)
    chat_ml_sample = build_chatml_with_profile_only(system_content, clean_text)
    logger.info("Using profile description for voice guidance")
else:
    # Basic generation (default voice)
    chat_ml_sample = build_basic_chatml(scene_description, clean_text)
    logger.info("Using default voice (no reference)")
```

**Priority order**:
1. Reference audio (if available) - highest quality
2. Profile description (if no audio) - text guidance
3. Default voice (if neither) - built-in voice

---

#### Recommendation 4.2: Validate Profile Description Format

**Test if Higgs Audio respects profile format**:

```python
# Test with various profile descriptions
test_profiles = [
    "Male, American accent, friendly tone, moderate pace",
    "Female, British accent, professional, calm",
    "SPEAKER0: Young adult male, energetic"
]

# Generate test audios and compare quality
for profile in test_profiles:
    audio = generate_with_profile(profile=profile, text="Test")
    # Analyze if profile characteristics are reflected
```

**Document findings**: If profile descriptions don't affect output, remove feature

---

## 📁 Suggested File Structure for Refactored Code

```
services/
├── chatmt_builder.py           # NEW: ChatML construction logic
│   ├── build_single_speaker_chatml()
│   ├── build_multi_speaker_chatml()
│   ├── build_profile_only_chatml()
│   └── load_and_encode_audio()
└── tts_service.py              # UPDATED: Use chatmt_builder

utils/
└── audio_processing.py         # UPDATED: Add base64 encoding helper
```

**Example `chatmt_builder.py`**:

```python
"""
ChatML construction for Higgs Audio generation.
Follows official Higgs Audio SDK patterns from TTS-Audio-Suite.
"""

from pathlib import Path
from typing import Optional
from boson_multimodal.data_types import ChatMLSample, Message, AudioContent
import base64
import io
import soundfile as sf


def load_and_encode_audio(audio_path: Path) -> str:
    """Load audio file and encode to base64"""
    audio_data, sample_rate = sf.read(str(audio_path))
    buffer = io.BytesIO()
    sf.write(buffer, audio_data, sample_rate, format='WAV')
    buffer.seek(0)
    return base64.b64encode(buffer.read()).decode('utf-8')


def build_single_speaker_chatml(
    text: str,
    system_prompt: str,
    reference_audio_base64: Optional[str] = None,
    reference_transcript: Optional[str] = None
) -> ChatMLSample:
    """
    Build ChatML for single-speaker generation with optional voice cloning.

    Pattern follows TTS-Audio-Suite higgs_audio.py:531-585
    """
    messages = []

    # System prompt
    messages.append(Message(role="system", content=system_prompt))

    # Reference audio (if provided)
    if reference_audio_base64:
        # Reference transcript in system message
        if reference_transcript:
            messages.append(Message(role="system", content=reference_transcript))

        # Reference audio in assistant message
        audio_content = AudioContent(raw_audio=reference_audio_base64, audio_url="")
        messages.append(Message(role="assistant", content=[audio_content]))

    # Target text
    messages.append(Message(role="user", content=text))

    return ChatMLSample(messages=messages)


def build_multi_speaker_chatml(
    text: str,
    system_prompt: str,
    speaker0_audio_base64: str,
    speaker0_transcript: str,
    speaker1_audio_base64: Optional[str] = None,
    speaker1_transcript: Optional[str] = None,
    use_system_context: bool = True
) -> ChatMLSample:
    """
    Build ChatML for multi-speaker generation.

    Pattern follows TTS-Audio-Suite higgs_audio.py:357-510

    Args:
        use_system_context: If True, use system context mode (both speakers in system)
                           If False, use conversation mode (speakers as assistants)
    """
    messages = []

    # System prompt
    messages.append(Message(role="system", content=system_prompt))

    if use_system_context:
        # System context mode: Both speakers in system messages
        # Speaker 0
        if speaker0_transcript:
            messages.append(Message(role="system", content=f"SPEAKER0 reference: {speaker0_transcript}"))
        audio0 = AudioContent(raw_audio=speaker0_audio_base64, audio_url="")
        messages.append(Message(role="system", content=[audio0]))

        # Speaker 1
        if speaker1_audio_base64:
            if speaker1_transcript:
                messages.append(Message(role="system", content=f"SPEAKER1 reference: {speaker1_transcript}"))
            audio1 = AudioContent(raw_audio=speaker1_audio_base64, audio_url="")
            messages.append(Message(role="system", content=[audio1]))
    else:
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

    # Target text
    messages.append(Message(role="user", content=text))

    return ChatMLSample(messages=messages)


def validate_chatml(chat_sample: ChatMLSample) -> bool:
    """Validate ChatML structure"""
    if not isinstance(chat_sample, ChatMLSample):
        return False
    if not chat_sample.messages:
        return False
    if not all(isinstance(m, Message) for m in chat_sample.messages):
        return False
    return True
```

---

## 🧪 Testing Plan

### Test 1: Basic ChatML Construction
```python
def test_chatml_objects():
    """Verify ChatML uses proper SDK objects"""
    from services.chatmt_builder import build_single_speaker_chatml
    from boson_multimodal.data_types import ChatMLSample, Message

    chat_sample = build_single_speaker_chatml(
        text="Hello world",
        system_prompt="Generate audio"
    )

    assert isinstance(chat_sample, ChatMLSample)
    assert all(isinstance(m, Message) for m in chat_sample.messages)
    print("✓ ChatML construction uses proper SDK objects")
```

### Test 2: Reference Audio Encoding
```python
def test_reference_audio_encoding():
    """Verify reference audio is base64-encoded"""
    from services.chatmt_builder import load_and_encode_audio, build_single_speaker_chatml

    # Create test audio
    audio_path = Path("test_voice.wav")
    # ... create test audio file ...

    # Encode audio
    audio_base64 = load_and_encode_audio(audio_path)
    assert isinstance(audio_base64, str)
    assert len(audio_base64) > 0

    # Build ChatML with reference audio
    chat_sample = build_single_speaker_chatml(
        text="Test",
        system_prompt="Generate audio",
        reference_audio_base64=audio_base64,
        reference_transcript="Test transcript"
    )

    # Verify audio is in assistant message
    audio_msg = [m for m in chat_sample.messages if m.role == "assistant"][0]
    assert audio_msg.content[0].raw_audio == audio_base64
    print("✓ Reference audio properly encoded and included")
```

### Test 3: Message Role Sequence
```python
def test_message_roles():
    """Verify correct message role sequence"""
    from services.chatmt_builder import build_single_speaker_chatml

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

### Test 4: Multi-Speaker ChatML
```python
def test_multi_speaker_chatml():
    """Verify multi-speaker ChatML construction"""
    from services.chatmt_builder import build_multi_speaker_chatml

    # Test system context mode
    chat_sample = build_multi_speaker_chatml(
        text="[SPEAKER0] Hello [SPEAKER1] Hi",
        system_prompt="Generate audio",
        speaker0_audio_base64="audio0_base64",
        speaker0_transcript="Speaker 0 reference",
        speaker1_audio_base64="audio1_base64",
        speaker1_transcript="Speaker 1 reference",
        use_system_context=True
    )

    # Verify SPEAKER0 and SPEAKER1 labels
    system_msgs = [m.content for m in chat_sample.messages if m.role == "system"]
    assert any("SPEAKER0" in str(m) for m in system_msgs)
    assert any("SPEAKER1" in str(m) for m in system_msgs)
    print("✓ Multi-speaker ChatML properly constructed")
```

### Test 5: Stop Strings Included
```python
def test_stop_strings():
    """Verify stop strings are always included"""
    # Mock generation call
    gen_params = prepare_generation_params(...)

    assert "stop_strings" in gen_params
    assert "<|end_of_text|>" in gen_params["stop_strings"]
    assert "<|eot_id|>" in gen_params["stop_strings"]
    print("✓ Stop strings included in generation")
```

### Test 6: End-to-End Generation
```python
def test_e2e_generation_with_reference():
    """Test full generation pipeline with reference audio"""
    response = client.post("/generate", json={
        "text": "Hello, this is a test.",
        "voiceId": "test_voice",
        "temperature": 0.3
    })

    assert response.status_code == 200
    data = response.json()
    assert "audioBase64" in data
    assert data["durationSeconds"] > 0
    print("✓ End-to-end generation successful")
```

---

## 📋 Implementation Checklist

### Phase 1: Critical Fixes (Do First) ⚠️
- [ ] Add imports for SDK objects (`ChatMLSample`, `Message`, `AudioContent`)
- [ ] Create `load_and_encode_audio()` helper function
- [ ] Update ChatML construction to use SDK objects (not dicts)
- [ ] Convert reference audio to base64 (not file paths)
- [ ] Fix message role sequence (reference text in `system`, not `user`)
- [ ] Add `stop_strings` parameter to all generations
- [ ] Test basic generation with reference audio

### Phase 2: Parameter Improvements (Do Second) 🔥
- [ ] Add `top_k` validation (None if ≤ 0)
- [ ] Add `force_audio_gen` parameter to request model
- [ ] Add `force_audio_gen` to generation call
- [ ] Test parameter validation

### Phase 3: Multi-Speaker Support (Do Third) 🎭
- [ ] Create `MultiSpeakerMode` enum
- [ ] Add multi-speaker fields to request model
- [ ] Implement `build_multi_speaker_chatml()` function
- [ ] Update generation endpoint to support multi-speaker
- [ ] Test multi-speaker generation

### Phase 4: Refactoring (Optional but Recommended) 📁
- [ ] Create `services/chatmt_builder.py` module
- [ ] Move ChatML construction logic to chatmt_builder
- [ ] Update `tts_service.py` to use chatmt_builder
- [ ] Add comprehensive tests

### Phase 5: Testing & Validation ✅
- [ ] Run all unit tests
- [ ] Test with Unity client
- [ ] Compare voice quality before/after
- [ ] Verify no regressions

---

## 💡 Key Takeaways

### ✅ What TTS-Audio-Suite Does Right
1. Uses proper SDK objects (`ChatMLSample`, `Message`, `AudioContent`)
2. Base64-encodes audio for ChatML
3. Correct message role sequence
4. Comprehensive parameter passing
5. True multi-speaker support with two modes
6. Always includes stop strings

### ❌ What Your API Does Wrong
1. Uses plain dicts instead of SDK objects
2. Uses file paths instead of base64 audio
3. Reference text in wrong message role
4. Missing stop strings
5. Limited multi-speaker support
6. Missing parameter validation

### 🎯 Priority Actions
1. **CRITICAL**: Fix ChatML construction (SDK objects + base64 audio)
2. **HIGH**: Add stop strings
3. **HIGH**: Fix message role sequence
4. **MEDIUM**: Add multi-speaker support
5. **LOW**: Validate profile description feature

---

## 📚 References

**TTS-Audio-Suite Implementation**:
- `higgs_audio.py:512-629` - Single speaker ChatML
- `higgs_audio.py:357-510` - Multi-speaker ChatML
- `higgs_audio.py:631-670` - Audio to base64 conversion

**Official Higgs Audio SDK**:
- `boson_multimodal.data_types.ChatMLSample`
- `boson_multimodal.data_types.Message`
- `boson_multimodal.data_types.AudioContent`
- `boson_multimodal.serve.serve_engine.HiggsAudioServeEngine`

**Your Current API**:
- `higgs_audio_api.py:~400-680` - Generation endpoint
- `higgs_audio_api.py:~214-235` - Profile description builder

---

**Document Version**: 1.0
**Analysis Date**: 2025
**Next Steps**: Implement Phase 1 (Critical Fixes) immediately
**Estimated Effort**: 4-6 hours for complete refactoring
