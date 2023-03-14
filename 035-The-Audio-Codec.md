# Operation

The audio codec is the analog interface to the transmitter and receiver chains.  It receives audio from the demodulator and digitizes it, and perform the function in reverse to provide audio for the modulation in the transmitter.  The codec provides receive audio for the operator speaker / headphone, and a microphone input for phone operation.

The sBitx upon which the Acorn is based uses a Wolfson WM8731 codec.  Initially this chip was tried in the design, but issues with stability and consistent operation were encountered.  The IQAudio Codec Zero was chosen as a development replacement as it was available at the time and satisfied the requirement of stereo audio capture.

Support for other available codecs is planned so that the builder will have multiple codec choices.

# Code

The codec is selected at compile time in acorn-server.h by uncommenting one of these lines:

    #define CODEC_WM8731
    #define CODEC_IQAUDIO_CODEC_ZERO

Settings for each codec are in sdr.h:

    #if defined(CODEC_WM8731)
      #define SOUND_THREAD_START_DEVICE "plughw:0,0"
      #define AUDIO_CARD_NAME "hw:0"
      #define AUDIO_CARD_ELEMENT_RX_VOL "Master"
      #define AUDIO_CARD_ELEMENT_RX_GAIN "Capture"
    #endif

    #if defined(CODEC_IQAUDIO_CODEC_ZERO)
      #define SOUND_THREAD_START_DEVICE "sysdefault"
      #define AUDIO_CARD_NAME "sysdefault"
      #define AUDIO_CARD_ELEMENT_RX_VOL "Headphone"
      #define AUDIO_CARD_ELEMENT_RX_GAIN "Aux"
    #endif 

# Codec Testing

ALSA ([Advanced Linux Sound Architecture](https://alsa-project.org/wiki/Main_Page)) is used to interface with the codec.  ALSA is quite a beast for the uninitiated.

You can test the codec by playing a song:

    sudo aplay -D sysdefault ~/acorn/testing/codec/test.wav

To list codec devices, use these commands:

    sudo aplay -l

    sudo aplay -L

`/proc/asound` contains all information on all codecs in the system.

Other useful utilities include `amixer` and `alsamixer`.

Using `amixer` you can discover what controls an audio device has.

The IQAudio Codec Zero:

    pi@echo:~/acorn $ amixer -c 0 scontrols|more

    Simple mixer control 'Headphone',0
    Simple mixer control 'Headphone Gain Ramping',0
    Simple mixer control 'Headphone ZC',0
    Simple mixer control 'Lineout',0
    Simple mixer control 'Lineout Gain Ramping',0
    Simple mixer control 'Mic 1',0
    Simple mixer control 'Mic 1 Amp Source MUX',0
    Simple mixer control 'Mic 2',0
    Simple mixer control 'Mic 2 Amp Source MUX',0
    Simple mixer control 'Aux',0
    Simple mixer control 'Aux Gain Ramping',0
    Simple mixer control 'Aux ZC',0
    Simple mixer control 'Mixin Gain Ramping',0
    Simple mixer control 'Mixin Left Aux Left',0
    Simple mixer control 'Mixin Left Mic 1',0
    Simple mixer control 'Mixin Left Mic 2',0
    Simple mixer control 'Mixin Left Mixin Right',0
    Simple mixer control 'Mixin PGA',0
    Simple mixer control 'Mixin PGA ZC',0
    Simple mixer control 'Mixin Right Aux Right',0
    Simple mixer control 'Mixin Right Mic 1',0
    Simple mixer control 'Mixin Right Mic 2',0
    Simple mixer control 'Mixin Right Mixin Left',0
    Simple mixer control 'Mixout Left Aux Left',0
    Simple mixer control 'Mixout Left Aux Left Invert',0
    Simple mixer control 'Mixout Left DAC Left',0
    Simple mixer control 'Mixout Left Mixin Left',0
    Simple mixer control 'Mixout Left Mixin Left Invert',0
    Simple mixer control 'Mixout Left Mixin Right',0
    Simple mixer control 'Mixout Left Mixin Right Invert',0
    Simple mixer control 'Mixout Right Aux Right',0
    Simple mixer control 'Mixout Right Aux Right Invert',0
    Simple mixer control 'Mixout Right DAC Right',0
    Simple mixer control 'Mixout Right Mixin Left',0
    Simple mixer control 'Mixout Right Mixin Left Invert',0
    Simple mixer control 'Mixout Right Mixin Right',0
    Simple mixer control 'Mixout Right Mixin Right Invert',0
    Simple mixer control 'ADC',0
    Simple mixer control 'ADC Gain Ramping',0
    Simple mixer control 'ADC HPF',0
    Simple mixer control 'ADC HPF Cutoff',0
    Simple mixer control 'ADC Voice Cutoff',0
    Simple mixer control 'ADC Voice Mode',0
    Simple mixer control 'ALC',0
    Simple mixer control 'ALC Anticlip Level',0
    Simple mixer control 'ALC Anticlip Mode',0
    Simple mixer control 'ALC Attack Rate',0
    Simple mixer control 'ALC Hold Time',0
    Simple mixer control 'ALC Integ Attack Rate',0
    Simple mixer control 'ALC Integ Release Rate',0
    Simple mixer control 'ALC Max Analog Gain',0
    Simple mixer control 'ALC Max Attenuation',0
    Simple mixer control 'ALC Max Gain',0
    Simple mixer control 'ALC Max Threshold',0
    Simple mixer control 'ALC Min Analog Gain',0
    Simple mixer control 'ALC Min Threshold',0
    Simple mixer control 'ALC Noise Threshold',0
    Simple mixer control 'ALC Release Rate',0
    Simple mixer control 'AUX Jack',0
    Simple mixer control 'DAC',0
    Simple mixer control 'DAC EQ',0
    Simple mixer control 'DAC EQ1',0
    Simple mixer control 'DAC EQ2',0
    Simple mixer control 'DAC EQ3',0
    Simple mixer control 'DAC EQ4',0
    Simple mixer control 'DAC EQ5',0
    Simple mixer control 'DAC Gain Ramping',0
    Simple mixer control 'DAC HPF',0
    Simple mixer control 'DAC HPF Cutoff',0
    Simple mixer control 'DAC Invert',0
    Simple mixer control 'DAC Left Source MUX',0
    Simple mixer control 'DAC Mono',0
    Simple mixer control 'DAC NG',0
    Simple mixer control 'DAC NG OFF Threshold',0
    Simple mixer control 'DAC NG ON Threshold',0
    Simple mixer control 'DAC NG Rampdown Rate',0
    Simple mixer control 'DAC NG Rampup Rate',0
    Simple mixer control 'DAC NG Setup Time',0
    Simple mixer control 'DAC Right Source MUX',0
    Simple mixer control 'DAC Soft Mute',0
    Simple mixer control 'DAC Soft Mute Rate',0
    Simple mixer control 'DAC Voice Cutoff',0
    Simple mixer control 'DAC Voice Mode',0
    Simple mixer control 'DAI Left Source MUX',0
    Simple mixer control 'DAI Right Source MUX',0
    Simple mixer control 'DMIC',0
    Simple mixer control 'Gain Ramping Rate',0
    Simple mixer control 'HP Jack',0
    Simple mixer control 'MIC Jack',0
    Simple mixer control 'Onboard MIC',0


The WM8731:

    pi@sbitx:~ $ amixer -c 0 scontrols|more

    Simple mixer control 'Master',0
    Simple mixer control 'Master Playback ZC',0
    Simple mixer control 'Sidetone',0
    Simple mixer control 'Line',0
    Simple mixer control 'Mic',0
    Simple mixer control 'Mic Boost',0
    Simple mixer control 'Playback Deemphasis',0
    Simple mixer control 'Capture',0
    Simple mixer control 'ADC High Pass Filter',0
    Simple mixer control 'Input Mux',0
    Simple mixer control 'Output Mixer HiFi',0
    Simple mixer control 'Output Mixer Line Bypass',0
    Simple mixer control 'Output Mixer Mic Sidetone',0
    Simple mixer control 'Store DC Offset',0

# Codec I/O to Hardware Mapping

       Codec               Hardware
    ------------    ----------------------------
    Left Output  -> Operator Speaker / Headphone

    Right Output -> Transmitter Modulator

    Left Input   <- Receiver Demodulator

    Right Input  <- Operator Microphone

# Adding Support for Other Codecs

TODO

# The IQAudio Codec Zero

Device List

    Mic 1 Volume
    Mic 2 Volume
    Aux Volume
    Mixin PGA Volume
    ADC Volume
    DAC Volume
    Headphone Volume
    Lineout Volume
    DAC EQ Switch
    DAC EQ1 Volume
    DAC EQ2 Volume
    DAC EQ3 Volume
    DAC EQ4 Volume
    DAC EQ5 Volume
    ADC HPF Switch
    ADC HPF Cutoff
    ADC Voice Mode Switch
    ADC Voice Cutoff
    DAC HPF Switch
    DAC HPF Cutoff
    DAC Voice Mode Switch
    DAC Voice Cutoff
    Mic 1 Switch
    Mic 2 Switch
    Aux Switch
    Mixin PGA Switch
    ADC Switch
    Headphone Switch
    Lineout Switch
    DAC Soft Mute Switch
    DAC Soft Mute Rate
    Aux ZC Switch
    Mixin PGA ZC Switch
    Headphone ZC Switch
    Aux Gain Ramping Switch
    Mixin Gain Ramping Switch
    ADC Gain Ramping Switch
    DAC Gain Ramping Switch
    Headphone Gain Ramping Switch
    Lineout Gain Ramping Switch
    Gain Ramping Rate
    DAC NG Switch
    DAC NG Setup Time
    DAC NG Rampup Rate
    DAC NG Rampdown Rate
    DAC NG OFF Threshold
    DAC NG ON Threshold
    DAC Mono Switch
    DAC Invert Switch
    DMIC Switch
    ALC Switch
    ALC Attack Rate
    ALC Release Rate
    ALC Hold Time
    ALC Integ Attack Rate
    ALC Integ Release Rate
    ALC Noise Threshold Volume
    ALC Min Threshold Volume
    ALC Max Threshold Volume
    ALC Max Attenuation Volume
    ALC Max Gain Volume
    ALC Min Analog Gain Volume
    ALC Max Analog Gain Volume
    ALC Anticlip Mode Switch
    ALC Anticlip Level
    HP Jack Switch
    MIC Jack Switch
    Onboard MIC Switch
    AUX Jack Switch
    Mic 1 Amp Source MUX
    Mic 2 Amp Source MUX
    Mixin Left Aux Left Switch
    Mixin Left Mic 1 Switch
    Mixin Left Mic 2 Switch
    Mixin Left Mixin Right Switch
    Mixin Right Aux Right Switch
    Mixin Right Mic 2 Switch
    Mixin Right Mic 1 Switch
    Mixin Right Mixin Left Switch
    DAI Left Source MUX
    DAI Right Source MUX
    DAC Left Source MUX
    DAC Right Source MUX
    Mixout Left Aux Left Switch
    Mixout Left Mixin Left Switch
    Mixout Left Mixin Right Switch
    Mixout Left DAC Left Switch
    Mixout Left Aux Left Invert Switch
    Mixout Left Mixin Left Invert Switch
    Mixout Left Mixin Right Invert Switch
    Mixout Right Aux Right Switch
    Mixout Right Mixin Right Switch
    Mixout Right Mixin Left Switch
    Mixout Right DAC Right Switch
    Mixout Right Aux Right Invert Switch
    Mixout Right Mixin Right Invert Switch
    Mixout Right Mixin Left Invert Switch



