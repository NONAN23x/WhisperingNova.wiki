This page was written for WhisperingNova(v1.0)

- When you run the program, it will attempt to record audio from your mic for 5 seconds.
- After successful capture of an audio stream, .wav file is generated that stores your audio, inside the `output/` directory
- Then this audio file is sent to openAI_Whisper docker container to attempt to transcribe the audio
- We now have an English transcription of your voice, we then send this data to deepL docker container to attempt voice translation, currently it will translate to Japanese
- At last we have obtained a Japanese translation of our voice, this translation is very human.
- The Japanese text is then sent to voicevox docker container to produce sound, which will be very human too.
- The recieved voice is then stored inside `output/` directory, and then python will attempt to play the audio
- Now we hear our voice converted to japanese