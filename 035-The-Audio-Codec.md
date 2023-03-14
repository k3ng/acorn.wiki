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

ALSA ([Advanced Linux Sound Architecture](https://alsa-project.org/wiki/Main_Page)) is used to interface with the codec.  ALSA is quite a beast for the uninitiated.  It's also a beast for the initiated.

You can test the codec by playing a song:

    sudo aplay -D sysdefault ~/acorn/testing/codec/test.wav

To list codec devices, use these commands:

    sudo aplay -l

    sudo aplay -L

`/proc/asound` contains all information on all codecs in the system.

Other useful utilities include `amixer` and `alsamixer`.

Using `amixer` you can discover what elements an audio device has.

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

Once you know the elements an audio device offers, you can view what control each elements supports using the `amixer` `sget` command and see the current settings for each control:

The IQAudio Codec Zero Aux Element:

    pi@echo:~/acorn $ amixer -c 0 sget Aux

      Simple mixer control 'Aux',0
        Capabilities: volume pswitch
        Playback channels: Front Left - Front Right
        Capture channels: Front Left - Front Right
        Limits: 0 - 63
        Front Left: 63 [100%] [15.00dB] Playback [on]
        Front Right: 63 [100%] [15.00dB] Playback [on]

This tells us the Aux element has volume and playback switch (pswitch) controls.   The volume control has a setting range of 0 to 63.



The WM8731 Master Element:

    pi@sbitx:~ $ amixer -c 0 sget Master

    Simple mixer control 'Master',0
      Capabilities: pvolume
      Playback channels: Front Left - Front Right
      Limits: Playback 0 - 127
      Mono:
      Front Left: Playback 102 [80%] [-19.00dB]
      Front Right: Playback 102 [80%] [-19.00dB]

This tells us the Aux element has a playback volume (pvolume) control with a setting range of 0 to 127.

Refer to the amixer man page for more information on this useful utility.  (Code for this utility is here: https://github.com/bear24rw/alsa-utils/blob/master/amixer/amixer.c )

# Codec I/O to Hardware Mapping

       Codec               Hardware
    ------------    ----------------------------
    Left Output  -> Operator Speaker / Headphone

    Right Output -> Transmitter Modulator

    Left Input   <- Receiver Demodulator

    Right Input  <- Operator Microphone

# Adding Support for Other Codecs

TODO



