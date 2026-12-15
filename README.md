# বাংলা Local TTS --- A to Z Setup Guide

**মডেল:** `Tanmoyshome/bn-parler-tts`\
**কম্পিউটার:** NVIDIA RTX 4060\
**OS:** Windows 10/11 + PowerShell\
**Python:** 3.11\
**Model folder:** `D:\BanglaTTS\models\bn-parler-tts`\
**Output:** `D:\BanglaTTS\output.wav`

এই README-তে এই সেটআপের ইনস্টলেশন, মডেল ডাউনলোড, GPU যাচাই, চালানোর নিয়ম
এবং সেটআপের সময় পাওয়া error ও সমাধান এক জায়গায় রাখা হয়েছে।

> **গুরুত্বপূর্ণ:** কিছু install command আগের সেটআপের তথ্য অনুযায়ী পুনর্গঠন করা
> হয়েছে। আগের লগে সব package install command সম্পূর্ণ দেখা যায়নি। তাই
> যেখানে প্রয়োজন সেখানে কমান্ডকে clean/reproducible setup command হিসেবে
> দেখানো হয়েছে; এগুলো হুবহু আগে টাইপ করা হয়েছিল---এমন দাবি করা হচ্ছে না।

------------------------------------------------------------------------

## 1. প্রয়োজনীয় জিনিস

-   Python 3.11 (এই প্রজেক্টে `py -3.11` ব্যবহার করা হয়েছে)
-   NVIDIA RTX 4060 এবং আপডেটেড NVIDIA driver
-   ইন্টারনেট সংযোগ --- প্রথমবার package/model/tokenizer ডাউনলোডের জন্য
-   মডেল ও output রাখার জন্য পর্যাপ্ত ডিস্ক স্পেস
-   PowerShell

Python 3.11 যাচাই:

``` powershell
py -3.11 --version
```

Python executable-এর অবস্থান:

``` text
C:\Users\Ripon\AppData\Local\Programs\Python\Python311\python.exe
```

## 2. Project folder তৈরি

PowerShell-এ একবারে একটি করে কমান্ড চালান:

``` powershell
New-Item -ItemType Directory -Force D:\BanglaTTS
```

``` powershell
New-Item -ItemType Directory -Force D:\BanglaTTS\models
```

``` powershell
New-Item -ItemType Directory -Force D:\BanglaTTS\output
```

এই সেটআপে WAV ফাইল সরাসরি `D:\BanglaTTS\output.wav`-এ save করা হয়।

## 3. Python package install

প্রথমে pip update:

``` powershell
py -3.11 -m pip install --upgrade pip
```

### 3.1 PyTorch CUDA 12.6

RTX GPU ব্যবহার করার জন্য CUDA-enabled PyTorch install করতে হবে। এই সেটআপে
CUDA 12.6 build ব্যবহার করা হয়েছিল:

``` powershell
py -3.11 -m pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu126
```

### 3.2 Parler-TTS ও প্রয়োজনীয় dependency

Parler-TTS GitHub source থেকে install:

``` powershell
py -3.11 -m pip install git+https://github.com/huggingface/parler-tts.git
```

অন্যান্য প্রয়োজনীয় package:

``` powershell
py -3.11 -m pip install transformers accelerate soundfile sentencepiece huggingface_hub
```

`hf download` command না থাকলে Hugging Face CLI package নিশ্চিত করুন:

``` powershell
py -3.11 -m pip install -U huggingface_hub
```

## 4. GPU ও PyTorch যাচাই

``` powershell
py -3.11 -c "import torch; print('PyTorch:', torch.__version__); print('CUDA:', torch.cuda.is_available()); print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'Not detected')"
```

সফল হলে এমন ফলাফল পাওয়া উচিত:

``` text
CUDA: True
GPU: NVIDIA GeForce RTX 4060
```

`CUDA: False` হলে GPU build/driver installation পরীক্ষা করুন। CPU-তে চললেও
এই project-এর লক্ষ্য RTX GPU acceleration।

## 5. Parler-TTS import পরীক্ষা

``` powershell
py -3.11 -c "from parler_tts import ParlerTTSForConditionalGeneration; from transformers import AutoTokenizer; print('Imports OK')"
```

`Imports OK` দেখালে package import ঠিক আছে।

## 6. Model download

এই project-এ ব্যবহৃত Hugging Face repository:

``` text
Tanmoyshome/bn-parler-tts
```

মডেলটি নির্দিষ্ট folder-এ download:

``` powershell
hf download Tanmoyshome/bn-parler-tts --local-dir "D:\BanglaTTS\models\bn-parler-tts"
```

ডাউনলোড শেষ হলে folder-এ সাধারণত এই ধরনের ফাইল থাকবে:

``` text
D:\BanglaTTS\models\bn-parler-tts\
    config.json
    generation_config.json
    model.safetensors
    preprocessor_config.json
    tokenizer.json
    tokenizer.model
    tokenizer_config.json
    special_tokens_map.json
    README.md
```

`model.safetensors` কয়েক GB হতে পারে। Download অসম্পূর্ণ হলে একই download
command আবার চালিয়ে resume/complete করুন।

## 7. Protobuf error এবং fix

### যে error হয়েছিল

``` text
ImportError: cannot import name 'runtime_version' from 'google.protobuf'
```

কারণ: Python environment-এ থাকা `protobuf 4.25.9` সংস্করণটি
`sentencepiece`-এর generated protobuf code-এর প্রয়োজনীয় `runtime_version`
API সরবরাহ করছিল না।

### যেভাবে ঠিক করা হয়েছিল

পুরোনো protobuf uninstall:

``` powershell
py -3.11 -m pip uninstall protobuf -y
```

তারপর নির্দিষ্ট সংস্করণ install:

``` powershell
py -3.11 -m pip install protobuf==5.29.5
```

পরীক্ষা:

``` powershell
py -3.11 -c "from google.protobuf import runtime_version; print('Protobuf OK')"
```

প্রত্যাশিত ফল:

``` text
Protobuf OK
```

### Dependency conflict warning

Install-এর সময় এই warning দেখা গিয়েছিল:

``` text
descript-audiotools 0.7.4 requires protobuf!=4.24.0,<5.0.0,>=3.19.6,
but you have protobuf 5.29.5 which is incompatible.
```

এটি pip dependency conflict warning। `protobuf 5.29.5` install সফল
হয়েছিল এবং Parler-TTS-এর tokenizer import error ঠিক হয়েছিল। তবে একই
Python environment-এ `descript-audiotools` ব্যবহার করলে তার compatibility
আলাদাভাবে পরীক্ষা করতে হবে।

## 8. Tokenizer সম্পর্কিত সমস্যা ও সমাধান

প্রথমবার local model folder থেকে একটি tokenizer load করার সময়
Transformers `LlamaTokenizerFast` conversion path ব্যবহার করেছিল। সেখানে
`sentencepiece` থেকে protobuf import করতে গিয়ে আগের `runtime_version`
error হয়েছিল।

বর্তমান working approach-এ দুটি tokenizer আলাদা করে load করা হয়:

1.  Description tokenizer: `google/flan-t5-large`
2.  Bengali text tokenizer: local model folder, `use_fast=False`

`google/flan-t5-large` tokenizer প্রথমবার internet থেকে download/cache
হবে। Windows-এ Hugging Face symlink warning আসতে পারে; সাধারণত এটি fatal
error নয়।

## 9. সম্পূর্ণ working test script

ফাইল তৈরি করুন:

``` powershell
notepad D:\BanglaTTS\test_tts.py
```

Notepad-এ নিচের সম্পূর্ণ code paste করে Save করুন।

``` python
import torch
import soundfile as sf
from pathlib import Path
from parler_tts import ParlerTTSForConditionalGeneration
from transformers import AutoTokenizer

# ==========================================
# CONFIGURATION
# ==========================================

MODEL = r"D:\BanglaTTS\models\bn-parler-tts"
OUTPUT = r"D:\BanglaTTS\output.wav"

TEXT = "আসসালামু আলাইকুম। বাংলাদেশ একটি সুন্দর দেশ। আজ আমরা বাংলা কণ্ঠস্বর তৈরি করছি।"

DESCRIPTION = (
    "A male Bengali speaker speaks clearly and naturally "
    "at a moderate pace with excellent recording quality."
)

# ==========================================
# GPU CHECK
# ==========================================

if not torch.cuda.is_available():
    raise RuntimeError("CUDA GPU not detected!")

DEVICE = "cuda:0"

print("=" * 50)
print("BANGLA PARLER TTS")
print("=" * 50)

print("GPU:", torch.cuda.get_device_name(0))
print(
    "VRAM:",
    round(torch.cuda.get_device_properties(0).total_memory / 1024**3, 2),
    "GB"
)

# ==========================================
# LOAD MODEL
# ==========================================

print("\n[1/4] Loading TTS model...")

model = ParlerTTSForConditionalGeneration.from_pretrained(
    MODEL,
    torch_dtype=torch.float16,
    local_files_only=True
).to(DEVICE)

model.eval()

print("Model loaded successfully!")

# ==========================================
# LOAD TOKENIZERS
# ==========================================

print("\n[2/4] Loading tokenizers...")

description_tokenizer = AutoTokenizer.from_pretrained(
    "google/flan-t5-large"
)

text_tokenizer = AutoTokenizer.from_pretrained(
    MODEL,
    use_fast=False,
    local_files_only=True
)

print("Tokenizers loaded!")

# ==========================================
# TOKENIZE INPUT
# ==========================================

print("\n[3/4] Preparing text...")

description_inputs = description_tokenizer(
    DESCRIPTION,
    return_tensors="pt"
).to(DEVICE)

text_inputs = text_tokenizer(
    TEXT,
    return_tensors="pt"
).to(DEVICE)

# ==========================================
# GENERATE AUDIO
# ==========================================

print("\nGenerating Bangla voice...")

with torch.inference_mode():
    output = model.generate(
        input_ids=description_inputs.input_ids,
        attention_mask=description_inputs.attention_mask,
        prompt_input_ids=text_inputs.input_ids,
        prompt_attention_mask=text_inputs.attention_mask
    )

# ==========================================
# SAVE AUDIO
# ==========================================

print("\n[4/4] Saving audio...")

# soundfile float16 support করে না; তাই float32-এ convert
audio = output.detach().float().cpu().numpy().squeeze()

Path(OUTPUT).parent.mkdir(parents=True, exist_ok=True)

sf.write(
    OUTPUT,
    audio,
    model.config.sampling_rate,
    subtype="PCM_16"
)

print("\n" + "=" * 50)
print("SUCCESS!")
print("Audio:", OUTPUT)
print("Sample Rate:", model.config.sampling_rate)
print("Format: WAV PCM 16-bit")
print("=" * 50)
```

## 10. Script চালানো

``` powershell
py -3.11 D:\BanglaTTS\test_tts.py
```

সফল হলে:

``` text
SUCCESS!
Audio: D:\BanglaTTS\output.wav
Sample Rate: 44100
Format: WAV PCM 16-bit
```

Output file:

``` text
D:\BanglaTTS\output.wav
```

## 11. যে Error-গুলো হয়েছিল এবং সমাধান

### Error 1 --- PowerShell-এ দুটি command একসাথে লেগে যাওয়া

ভুল command:

``` powershell
cd D:\BanglaTTSnotepad test_tts.py
```

Error:

``` text
Set-Location : A positional parameter cannot be found that accepts argument 'test_tts.py'.
```

কারণ: `cd` এবং `notepad` command-এর মাঝে নতুন line/সঠিক separator ছিল না।

সঠিক পদ্ধতি:

``` powershell
cd D:\BanglaTTS
```

তারপর আলাদা command:

``` powershell
notepad test_tts.py
```

অথবা সরাসরি absolute path ব্যবহার করুন:

``` powershell
notepad D:\BanglaTTS\test_tts.py
```

### Error 2 --- ভুল করে `↑py` command লেখা

লগে এই command দেখা গিয়েছিল:

``` powershell
^Xpy -3.11 -m pip uninstall protobuf -y
```

PowerShell এটিকে `↑py` command হিসেবে ধরেছিল এবং দেখিয়েছিল:

``` text
The term '↑py' is not recognized as the name of a cmdlet...
```

কারণ: command-এর আগে keyboard control/arrow character ঢুকে গিয়েছিল।

সমাধান: line পরিষ্কার করে শুধু command লিখুন:

``` powershell
py -3.11 -m pip uninstall protobuf -y
```

### Error 3 --- Protobuf runtime_version missing

``` text
ImportError: cannot import name 'runtime_version' from 'google.protobuf'
```

সমাধান:

``` powershell
py -3.11 -m pip uninstall protobuf -y
```

``` powershell
py -3.11 -m pip install protobuf==5.29.5
```

যাচাই:

``` powershell
py -3.11 -c "from google.protobuf import runtime_version; print('Protobuf OK')"
```

### Error 4 --- SoundFile float16 support করে না

প্রথম generation run-এ model audio তৈরি করেছিল, কিন্তু save করার সময় error
হয়েছিল:

``` text
ValueError: dtype must be one of ['float32', 'float64', 'int16', 'int32'] and not 'float16'
```

কারণ: GPU model output ছিল `float16`; `soundfile.write()` এই dtype
সরাসরি গ্রহণ করে না।

আগের ভুল code:

``` python
audio = output.cpu().numpy().squeeze()
sf.write("output.wav", audio, model.config.sampling_rate)
```

সঠিক code:

``` python
audio = output.detach().float().cpu().numpy().squeeze()

sf.write(
    r"D:\BanglaTTS\output.wav",
    audio,
    model.config.sampling_rate,
    subtype="PCM_16"
)
```

এতে GPU output-কে `float32`-এ convert করে WAV save করা হয়।

------------------------------------------------------------------------

## 12. Warning যেগুলো সাধারণত fatal নয়

### `Flash attention 2 is not installed`

``` text
Flash attention 2 is not installed
```

এটি warning। Flash Attention 2 না থাকলেও model স্বাভাবিকভাবে চলতে পারে।
এই সেটআপে এটি install করা বাধ্যতামূলক নয়।

### `torch.jit.script is deprecated`

``` text
FutureWarning: torch.jit.script is deprecated.
```

এটি PyTorch dependency-এর FutureWarning; সরাসরি generation বন্ধ করে না।

### Hugging Face symlink warning

``` text
Your machine does not support symlinks...
```

Windows Developer Mode/Administrator ছাড়া cache symlink তৈরি করতে না
পারলে এই warning আসে। Download/cache সাধারণত কাজ করে, তবে disk space
বেশি লাগতে পারে।

### Legacy tokenizer warning

``` text
You are using the default legacy behaviour...
```

Transformers tokenizer-এর compatibility notice। এটি নিজে থেকে fatal
error নয়।

### Attention mask warning

``` text
prompt_attention_mask is specified but attention_mask is not.
```

Generation চলার সময় model অতিরিক্ত attention mask তৈরি করার কথা জানায়। এই
run-এ এটি generation বন্ধ করেনি।

### Model config overwritten messages

``` text
Config of the text_encoder ... is overwritten by shared text_encoder config
```

Model load হওয়ার সময় architecture/config information দেখায়। Model load
সম্পন্ন হলে শুধু এই message-এর জন্য troubleshooting প্রয়োজন নেই।

------------------------------------------------------------------------

## 13. Project folder structure

``` text
D:\BanglaTTS\
│
├── test_tts.py
├── output.wav
│
└── models\
    └── bn-parler-tts\
        ├── config.json
        ├── generation_config.json
        ├── model.safetensors
        ├── preprocessor_config.json
        ├── tokenizer.json
        ├── tokenizer.model
        ├── tokenizer_config.json
        └── special_tokens_map.json
```

`google/flan-t5-large` tokenizer Hugging Face cache-এ আলাদাভাবে সংরক্ষিত
হয়; local model folder-এ সেটি থাকা বাধ্যতামূলক নয়।

## 14. ভবিষ্যতে শুধু TTS চালানোর নিয়ম

PowerShell খুলে:

``` powershell
py -3.11 D:\BanglaTTS\test_tts.py
```

নতুন Bengali text দিতে `test_tts.py`-এর `TEXT` variable পরিবর্তন করুন।

Voice description পরিবর্তন করতে `DESCRIPTION` variable পরিবর্তন করুন।

উদাহরণ:

``` python
DESCRIPTION = (
    "A deep male Bengali voice from Bangladesh, "
    "speaking naturally and clearly for professional narration."
)
```

**Accent note:** Description prompt দিয়ে বাংলাদেশি বাংলা উচ্চারণের
দিকনির্দেশ দেওয়া যায়, কিন্তু নির্দিষ্ট বাংলাদেশি আঞ্চলিক accent নিখুঁতভাবে
নিশ্চিত হয় না। Audio শুনে pronunciation ও voice quality যাচাই করতে হবে।

## 15. Quick diagnostics

একসাথে environment-এর গুরুত্বপূর্ণ বিষয় পরীক্ষা:

``` powershell
py -3.11 -c "import torch, transformers, soundfile, sentencepiece, google.protobuf; print('Torch:', torch.__version__); print('Transformers:', transformers.__version__); print('SoundFile:', soundfile.__version__); print('SentencePiece:', sentencepiece.__version__); print('Protobuf:', google.protobuf.__version__); print('CUDA:', torch.cuda.is_available()); print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'Not available')"
```

Model folder আছে কি না:

``` powershell
Test-Path "D:\BanglaTTS\models\bn-parler-tts\model.safetensors"
```

Output আছে কি না:

``` powershell
Test-Path "D:\BanglaTTS\output.wav"
```

------------------------------------------------------------------------

## 16. বর্তমান Setup Status

  -----------------------------------------------------------------------
  বিষয়                                অবস্থা
  ----------------------------------- -----------------------------------
  Python 3.11                         ব্যবহার করা হয়েছে

  NVIDIA RTX 4060                     শনাক্ত হয়েছে

  PyTorch CUDA                        `CUDA: True` পাওয়া গেছে

  Parler-TTS import                   `Imports OK`

  Model download                      সম্পন্ন

  Tokenizer                           load হয়েছে

  Audio generation                    generation stage পর্যন্ত সফল

  WAV export                          float16 error হয়েছিল; float32
                                      conversion দিয়ে fix দেওয়া হয়েছে
  -----------------------------------------------------------------------

**শেষ যাচাই:** এই README তৈরির সময় float32 conversion-সহ সংশোধিত
script-এর পরবর্তী সফল WAV playback/log এখনও নিশ্চিত করা হয়নি। Script
চালিয়ে `SUCCESS!` এবং `output.wav` তৈরি হওয়া যাচাই করুন।

------------------------------------------------------------------------

## 17. দরকারি Command Reference

``` powershell
# Python version
py -3.11 --version

# Pip update
py -3.11 -m pip install --upgrade pip

# GPU check
py -3.11 -c "import torch; print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'No GPU')"

# Import check
py -3.11 -c "from parler_tts import ParlerTTSForConditionalGeneration; from transformers import AutoTokenizer; print('Imports OK')"

# Model download
hf download Tanmoyshome/bn-parler-tts --local-dir "D:\BanglaTTS\models\bn-parler-tts"

# Run TTS
py -3.11 D:\BanglaTTS\test_tts.py

# Open project folder
explorer D:\BanglaTTS
```

**শেষ কথা:** Model প্রথমবার download/cache হওয়ার পর পরবর্তী generation-এ
local model file ব্যবহার হবে। তবে `google/flan-t5-large` tokenizer cache
মুছে গেলে বা নতুন Windows/Python environment হলে সেটি আবার download লাগতে
পারে।
