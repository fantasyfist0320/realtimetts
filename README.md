# RealtimeTTS

## About the Project

RealtimeTTS is a text-to-speech (TTS) library designed for real-time applications. It stands out in its ability to convert text streams fast into high-quality auditory output with minimal latency.

> **Important:** [Installation](#installation) has changed to allow more customization. Please use `pip install realtimetts[all]` instead of `pip install realtimetts` now. More [info here](#installation).

## Key Features

- **Low Latency**
  - almost instantaneous text-to-speech conversion
  - compatible with LLM outputs
- **High-Quality Audio**
  - generates clear and natural-sounding speech
- **Multiple TTS Engine Support**
  - supports OpenAI TTS, Elevenlabs, Azure Speech Services, Coqui TTS, StyleTTS2, Piper, gTTS, Edge TTS, Parler TTS, Kokoro and System TTS
- **Multilingual**
- **Robust and Reliable**:
  - ensures continuous operation through a fallback mechanism
  - switches to alternative engines in case of disruptions guaranteeing consistent performance and reliability, which is vital for critical and professional use cases

## Tech Stack

This library uses:

- **Text-to-Speech Engines**
  - **OpenAIEngine** 🌐: OpenAI's TTS with 6 premium voices
  - **CoquiEngine** 🏠: High-quality neural TTS with local processing
  - **AzureEngine** 🌐: Microsoft's TTS with 500k free chars/month
  - **ElevenlabsEngine** 🌐: Premium voice quality with extensive options
  - **GTTSEngine** 🌐: Free Google Translate TTS, no GPU needed
  - **EdgeEngine** 🌐: Edge free TTS service (Microsoft Azure)
  - **ParlerEngine** 🏠: Local neural TTS for high-end GPUs
  - **SystemEngine** 🏠: Built-in system TTS for quick setup
  - **PiperEngine** 🏠: Very fast TTS system, also runs on Raspberry Pi 
  - **StyleTTS2Engine** 🏠: Expressive, natural speech
  - **OrpheusEngine** 🏠: Llama‑powered TTS with emotion tags
  - **ZipVoiceEngine** 🏠: 123M zero‑shot model, state‑of‑the‑art quality
  - **PocketTTSEngine** 🏠: Kyutai Labs 100M model, CPU-optimized with voice cloning
  - **NeuTTSEngine** 🏠: Voice cloning with 3-second reference audio

🏠 Local processing (no internet required)
🌐 Requires internet connection

- **Sentence Boundary Detection**
  - **NLTK Sentence Tokenizer**: Natural Language Toolkit's sentence tokenizer for straightforward text-to-speech tasks in English or when simplicity is preferred.
  - **Stanza Sentence Tokenizer**: Stanza sentence tokenizer for working with multilingual text or when higher accuracy and performance are required.

*By using "industry standard" components RealtimeTTS offers a reliable, high-end technological foundation for developing advanced voice solutions.*

## Installation

> **Note:** Basic Installation with `pip install realtimetts` is not recommended anymore, use `pip install realtimetts[all]` instead.

> **Note:** Set `output_device_index` in TextToAudioStream if needed. Linux users: Install portaudio via `apt-get install -y portaudio19-dev` | MacOS users: Install portaudio via `brew install portaudio`

The RealtimeTTS library provides installation options for various dependencies for your use case. Here are the different ways you can install RealtimeTTS depending on your needs:

### Full Installation

To install RealtimeTTS with support for all TTS engines:

```bash
pip install -U realtimetts[all]
```

### Custom Installation

Install only required dependencies using these options:

- **all**: Complete package with all engines
- **system**: Local system TTS via pyttsx3
- **azure**: Azure Speech Services support
- **elevenlabs**: ElevenLabs API integration
- **openai**: OpenAI TTS services
- **gtts**: Google Text-to-Speech
- **edge**: Microsoft Edge TTS
- **coqui**: Coqui TTS engine
- **minimal**: Core package only (for custom engine development)

Example: `pip install realtimetts[all]`, `pip install realtimetts[azure]`, `pip install realtimetts[azure,elevenlabs,openai]`

### Virtual Environment Installation

For those who want to perform a full installation within a virtual environment, follow these steps:

```bash
python -m venv env_realtimetts
env_realtimetts\Scripts\activate.bat
python.exe -m pip install --upgrade pip
pip install -U realtimetts[all]
```

More information about [CUDA installation](#cuda-installation).

## Engine Requirements

Different engines supported by RealtimeTTS have unique requirements. Ensure you fulfill these requirements based on the engine you choose.

### SystemEngine
The `SystemEngine` works out of the box with your system's built-in TTS capabilities. No additional setup is needed.

### GTTSEngine
The `GTTSEngine` works out of the box using Google Translate's text-to-speech API. No additional setup is needed.

### OpenAIEngine
To use the `OpenAIEngine`:
- set environment variable OPENAI_API_KEY
- install ffmpeg (see [CUDA installation](#cuda-installation) point 3)

### AzureEngine
To use the `AzureEngine`, you will need:
- Microsoft Azure Text-to-Speech API key (provided via AzureEngine constructor parameter "speech_key" or in the environment variable AZURE_SPEECH_KEY)
- Microsoft Azure service region.

Make sure you have these credentials available and correctly configured when initializing the `AzureEngine`.

### ElevenlabsEngine
For the `ElevenlabsEngine`, you need:
- Elevenlabs API key (provided via ElevenlabsEngine constructor parameter "api_key" or in the environment variable ELEVENLABS_API_KEY)
- `mpv` installed on your system (essential for streaming mpeg audio, Elevenlabs only delivers mpeg).

  🔹 **Installing `mpv`:**
  - **macOS**:
    ```bash
    brew install mpv
    ```

  - **Linux and Windows**: Visit [mpv.io](https://mpv.io/) for installation instructions.

### PiperEngine

**PiperEngine** offers high-quality, real-time text-to-speech synthesis using the Piper model.

- **Separate Installation:**
  - Piper must be installed independently from RealtimeTTS. Follow the [Piper installation tutorial for Windows](https://www.youtube.com/watch?v=GGvdq3giiTQ).

- **Configuration:**
  - Provide the correct paths to the Piper executable and voice model files when initializing `PiperEngine`.
  - Ensure that the `PiperVoice` is correctly set up with the model and configuration files.

### CoquiEngine

Delivers high quality, local, neural TTS with voice-cloning.

Downloads a neural TTS model first. In most cases it be fast enough for Realtime using GPU synthesis. Needs around 4-5 GB VRAM.

- to clone a voice submit the filename of a wave file containing the source voice as "voice" parameter to the CoquiEngine constructor
- voice cloning works best with a 22050 Hz mono 16bit WAV file containing a short (~5-30 sec) sample

On most systems GPU support will be needed to run fast enough for realtime, otherwise you will experience stuttering.

## Quick Start

Here's a basic usage example:

```python
from RealtimeTTS import TextToAudioStream, SystemEngine, AzureEngine, ElevenlabsEngine

engine = SystemEngine() # replace with your TTS engine
stream = TextToAudioStream(engine)
stream.feed("Hello world! How are you today?")
stream.play_async()
```

## Feed Text

You can feed individual strings:

```python
stream.feed("Hello, this is a sentence.")
```

Or you can feed generators and character iterators for real-time streaming:

```python
def write(prompt: str):
    for chunk in openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=[{"role": "user", "content" : prompt}],
        stream=True
    ):
        if (text_chunk := chunk["choices"][0]["delta"].get("content")) is not None:
            yield text_chunk

text_stream = write("A three-sentence relaxing speech.")

stream.feed(text_stream)
```

```python
char_iterator = iter("Streaming this character by character.")
stream.feed(char_iterator)
```

## Playback

Asynchronously:

```python
stream.play_async()
while stream.is_playing():
    time.sleep(0.1)
```

Synchronously:

```python
stream.play()
```

## Testing the Library

The test subdirectory contains a set of scripts to help you evaluate and understand the capabilities of the RealtimeTTS library.

Note that most of the tests still rely on the "old" OpenAI API (<1.0.0). Usage of the new OpenAI API is demonstrated in openai_1.0_test.py.

- **simple_test.py**
    - **Description**: A "hello world" styled demonstration of the library's simplest usage.

- **complex_test.py**
    - **Description**: A comprehensive demonstration showcasing most of the features provided by the library.

- **coqui_test.py**
    - **Description**: Test of local coqui TTS engine.

- **translator.py**
    - **Dependencies**: Run `pip install openai realtimestt`.
    - **Description**: Real-time translations into six different languages.

- **openai_voice_interface.py**
    - **Dependencies**: Run `pip install openai realtimestt`.
    - **Description**: Wake word activated and voice based user interface to the OpenAI API.

- **advanced_talk.py**
    - **Dependencies**: Run `pip install openai keyboard realtimestt`.
    - **Description**: Choose TTS engine and voice before starting AI conversation.

- **minimalistic_talkbot.py**
    - **Dependencies**: Run `pip install openai realtimestt`.
    - **Description**: A basic talkbot in 20 lines of code.

- **simple_llm_test.py**
    - **Dependencies**: Run `pip install openai`.
    - **Description**: Simple demonstration of how to integrate the library with large language models (LLMs).

- **test_callbacks.py**
    - **Dependencies**: Run `pip install openai`.
    - **Description**: Showcases the callbacks and lets you check the latency times in a real-world application environment.

## Pause, Resume & Stop

Pause the audio stream:

```python
stream.pause()
```

Resume a paused stream:

```python
stream.resume()
```

Stop the stream immediately:

```python
stream.stop()
```

## Requirements Explained

- **Python Version**:
  - **Required**: Python >= 3.9, < 3.13
  - **Reason**: The library depends on the GitHub library "TTS" from coqui, which requires Python versions in this range.

- **PyAudio**: to create an output audio stream

- **stream2sentence**: to split the incoming text stream into sentences

- **pyttsx3**: System text-to-speech conversion engine

- **pydub**: to convert audio chunk formats

- **azure-cognitiveservices-speech**: Azure text-to-speech conversion engine

- **elevenlabs**: Elevenlabs text-to-speech conversion engine

- **coqui-TTS**: Coqui's XTTS text-to-speech library for high-quality local neural TTS

  Shoutout to [Idiap Research Institute](https://github.com/idiap) for maintaining a [fork of coqui tts](https://github.com/idiap/coqui-ai-TTS).

- **openai**: to interact with OpenAI's TTS API

- **gtts**: Google translate text-to-speech conversion


## Configuration

### Initialization Parameters for `TextToAudioStream`

When you initialize the `TextToAudioStream` class, you have various options to customize its behavior. Here are the available parameters:

#### `engine` (BaseEngine)
- **Type**: `Union[BaseEngine, List[BaseEngine]]`
- **Required**: Yes
- **Description**: The core engine(s) used for text-to-audio synthesis.  
  - If a single engine instance is provided, it will be used for all synthesis tasks.  
  - If a list of engine instances is provided, the system uses them for fallback mechanisms.  

#### `on_text_stream_start` (callable)
- **Type**: `Callable`
- **Required**: No
- **Description**: A callback function triggered when the text streaming process begins.  
  - **Use Case**: Displaying a "Processing..." status message or initializing resources.  
  - **Signature**: `on_text_stream_start() -> None`.

#### `on_text_stream_stop` (callable)
- **Type**: `Callable`
- **Required**: No
- **Description**: A callback function triggered when the text streaming process ends.  
  - **Use Case**: Cleaning up resources or signaling that the text-to-speech pipeline has completed processing.  
  - **Signature**: `on_text_stream_stop() -> None`.

#### `on_audio_stream_start` (callable)
- **Type**: `Callable`
- **Required**: No
- **Description**: A callback function triggered when the audio playback starts.  
  - **Use Case**: Logging playback events or updating UI elements to reflect active audio playback.  
  - **Signature**: `on_audio_stream_start() -> None`.

#### `on_audio_stream_stop` (callable)
- **Type**: `Callable`
- **Required**: No
- **Description**: A callback function triggered when the audio playback ends.  
  - **Use Case**: Resetting UI elements or initiating follow-up actions after playback.  
  - **Signature**: `on_audio_stream_stop() -> None`.

#### `on_character` (callable)
- **Type**: `Callable`
- **Required**: No
- **Description**: A callback function triggered for every character processed during synthesis.  
  - **Use Case**: Real-time visualization of character-level processing, useful for debugging or monitoring.  
  - **Signature**: `on_character(character: str) -> None`.

#### `on_word` (callable, optional)
- **Type**: `Callable`
- **Required**: No
- **Default**: `None`
- **Description**: A callback function triggered when a word starts playing. The callback receives an object (an instance of `TimingInfo`) that includes:
  - **word**: the text of the word,
  - **start_time**: the time offset (in seconds) when the word starts,
  - **end_time**: the time offset (in seconds) when the word ends.
- **Use Case**: Useful for tracking word-level progress or highlighting spoken words in a display.
- **Notes**: Currently supported only by AzureEngine and KokoroEngine (for English voices, both American and British). Other engines don't provide word-level timings.

#### `output_device_index` (int) ❗ NOT SUPPORTED for ElevenlabsEngine and EdgeEngine (MPV playout)
- **Type**: `int`
- **Required**: No
- **Default**: `None`
- **Description**: The index of the audio output device to use for playback.  
  - **How It Works**: The system will use the device corresponding to this index for audio playback. If `None`, the system's default audio output device is used.  
  - **Obtaining Device Indices**: Use PyAudio's device query methods to retrieve available indices.

#### `tokenizer` (string)
- **Type**: `str`
- **Required**: No
- **Default**: `"nltk"`
- **Description**: Specifies the tokenizer used for splitting text into sentences or fragments.  
  - **Supported Options**: `"nltk"` (default) and `"stanza"`.  
  - **Custom Tokenization**: You can provide a custom tokenizer by setting the `tokenize_sentences` parameter instead.

#### `language` (string)
- **Type**: `str`
- **Required**: No
- **Default**: `"en"`
- **Description**: Language code for sentence splitting.  
  - **Examples**: `"en"` for English, `"de"` for German, `"fr"` for French.  
  - Ensure that the tokenizer supports the specified language.

#### `muted` (bool)
- **Type**: `bool`
- **Required**: No
- **Default**: `False`
- **Description**: Controls whether audio playback is muted.
  - If `True`, audio playback is disabled and no audio stream will be opened, allowing the synthesis to generate audio data without playing it.  
  - **Use Case**: Useful for scenarios where you want to save audio to a file or process audio chunks without hearing the output.

#### `frames_per_buffer` (int)
- **Type**: `int`
- **Required**: No
- **Default**: `pa.paFramesPerBufferUnspecified`
- **Description**: Defines the number of audio frames processed per buffer by PyAudio.  
  - **Implications**:  
    - Lower values reduce latency but increase CPU usage.  
    - Higher values increase latency but reduce CPU load.  
  - If set to `pa.paFramesPerBufferUnspecified`, PyAudio selects a default value based on the platform and hardware.

##### `comma_silence_duration` (float)  
- **Type**: `float`  
- **Required**: No  
- **Default**: `0.0`  
- **Description**: Duration of silence (in seconds) inserted after a comma.  

##### `sentence_silence_duration` (float)  
- **Type**: `float`  
- **Required**: No  
- **Default**: `0.0`  
- **Description**: Duration of silence (in seconds) inserted after the end of a sentence.  

##### `default_silence_duration` (float)  
- **Type**: `float`  
- **Required**: No  
- **Default**: `0.0`  
- **Description**: Default silence duration (in seconds) between fragments when no punctuation rule applies.  

#### `playout_chunk_size` (int)
- **Type**: `int`
- **Required**: No
- **Default**: `-1`
- **Description**: Specifies the size of audio chunks (in bytes) to play out to the stream.  
  - **Behavior**:  
    - If `-1`, the chunk size is determined dynamically based on `frames_per_buffer` or a default internal value.  
    - Smaller chunk sizes can reduce latency but may increase overhead.  
    - Larger chunk sizes improve efficiency but may introduce playback delays.  

#### `level` (int)
- **Type**: `int`
- **Required**: No
- **Default**: `logging.WARNING`
- **Description**: Sets the logging level for the internal logger.  
  - **Examples**:  
    - `logging.DEBUG`: Detailed information for debugging.  
    - `logging.INFO`: General runtime information.  
    - `logging.WARNING`: Warnings about potential issues.  
    - `logging.ERROR`: Serious errors requiring attention.

#### Example Usage:

```python
engine = YourEngine()  # Substitute with your engine
stream = TextToAudioStream(
    engine=engine,
    on_text_stream_start=my_text_start_func,
    on_text_stream_stop=my_text_stop_func,
    on_audio_stream_start=my_audio_start_func,
    on_audio_stream_stop=my_audio_stop_func,
    level=logging.INFO
)
```

### Methods

#### `play` and `play_async`

These methods are responsible for executing the text-to-audio synthesis and playing the audio stream. The difference is that `play` is a blocking function, while `play_async` runs in a separate thread, allowing other operations to proceed.

##### Parameters:

###### `fast_sentence_fragment` (bool)
- **Default**: `True`
- **Description**: When set to `True`, the method will prioritize speed, generating and playing sentence fragments faster. This is useful for applications where latency matters.

###### `fast_sentence_fragment_allsentences` (bool)
- **Default**: `False`
- **Description**: When set to `True`, applies the fast sentence fragment processing to all sentences, not just the first one.

###### `fast_sentence_fragment_allsentences_multiple` (bool)
- **Default**: `False`
- **Description**: When set to `True`, allows yielding multiple sentence fragments instead of just a single one.

###### `buffer_threshold_seconds` (float)
- **Default**: `0.0`
- **Description**: Specifies the time in seconds for the buffering threshold, which impacts the smoothness and continuity of audio playback.

  - **How it Works**: Before synthesizing a new sentence, the system checks if there is more audio material left in the buffer than the time specified by `buffer_threshold_seconds`. If so, it retrieves another sentence from the text generator, assuming that it can fetch and synthesize this new sentence within the time window provided by the remaining audio in the buffer. This process allows the text-to-speech engine to have more context for better synthesis, enhancing the user experience.

  A higher value ensures that there's more pre-buffered audio, reducing the likelihood of silence or gaps during playback. If you experience breaks or pauses, consider increasing this value.

###### `minimum_sentence_length` (int)
- **Default**: `10`
- **Description**: Sets the minimum character length to consider a string as a sentence to be synthesized. This affects how text chunks are processed and played.

###### `minimum_first_fragment_length` (int)
- **Default**: `10`
- **Description**: The minimum number of characters required for the first sentence fragment before yielding.

###### `log_synthesized_text` (bool)
- **Default**: `False`
- **Description**: When enabled, logs the text chunks as they are synthesized into audio. Helpful for auditing and debugging.

###### `reset_generated_text` (bool)
- **Default**: `True`
- **Description**: If True, reset the generated text before processing.

###### `output_wavfile` (str)
- **Default**: `None`
- **Description**: If set, save the audio to the specified WAV file.

###### `on_sentence_synthesized` (callable)
- **Default**: `None`
- **Description**: A callback function that gets called after a single sentence fragment was synthesized.

###### `before_sentence_synthesized` (callable)
- **Default**: `None`
- **Description**: A callback function that gets called before a single sentence fragment gets synthesized.

###### `on_audio_chunk` (callable)
- **Default**: `None`
- **Description**: Callback function that gets called when a single audio chunk is ready.

###### `tokenizer` (str)
- **Default**: `"nltk"`
- **Description**: Tokenizer to use for sentence splitting. Currently supports "nltk" and "stanza".

###### `tokenize_sentences` (callable)
- **Default**: `None`
- **Description**: A custom function that tokenizes sentences from the input text. You can provide your own lightweight tokenizer if you are unhappy with nltk and stanza. It should take text as a string and return split sentences as a list of strings.

###### `language` (str)
- **Default**: `"en"`
- **Description**: Language to use for sentence splitting.

###### `context_size` (int)
- **Default**: `12`
- **Description**: The number of characters used to establish context for sentence boundary detection. A larger context improves the accuracy of detecting sentence boundaries.

###### `context_size_look_overhead` (int)
- **Default**: `12`
- **Description**: Additional context size for looking ahead when detecting sentence boundaries.

###### `muted` (bool)
- **Default**: `False`
- **Description**: If True, disables audio playback via local speakers. Useful when you want to synthesize to a file or process audio chunks without playing them.

###### `sentence_fragment_delimiters` (str)
- **Default**: `".?!;:,\n…)]}。-"`
- **Description**: A string of characters that are considered sentence delimiters.

###### `force_first_fragment_after_words` (int)
- **Default**: `15`
- **Description**: The number of words after which the first sentence fragment is forced to be yielded.
