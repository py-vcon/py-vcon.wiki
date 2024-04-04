# Python Package python-vcon (vcon CLI and library) Version 0.3 Released!

We are please to announce the release of py-vcon Version 0.3

You can get version 0.3 from pypi using:

    pip3 install python-vcon

[py-vcon documentation](../blob/main/README.md)

# Release Notes

## API Changes

We have had to make a few changes to the API from Version 0.2.
These will cause some incompatibilities, but we think they are a necessary change to evolve.

 1) FilterPlugin **filter** methods and other methods that perform HTTP requests are now async  
 The current version does not utilize this much, but we will leverage this more in a future release.  We wanted to make this change now rather than disrupt things in the future.
 2) FilterPlugin initialization options and **filter** method options are now derived from pydantic.BaseModel  
 This allows us to handle defaults, validation and generate documentation in a more robust way.

## New Features

 1) More documentation  
 Our main [README](../blob/main/README.md) is better organized and has more detail  
 The **FilterPlugin**s now generate their own [documentation](../blob/main/vcon/filter_plugins/README.md)  
 The **Vcon** class methods documentation is available in a [README](../blob/main/vcon/README.md)  
 The documentation in the code is better structured and more consistent

 2) [Deepgram](../blob/main/vcon/filter_plugins/README.md#vconfilter_pluginsimpldeepgramdeepgram) has been added as another transcription **FilterPlugin**    
 You will need to get a Deepgram key to use this hosted service.

 3) [OpenAI ChatGPT](../blob/main/vcon/filter_plugins/README.md#vconfilter_pluginsimplopenaiopenaichatcompletion) and other models are now availble as a **FilterPlugin** for analysis such as summarizing a dialog  
 You will need an OpenAI API key to use this hosted service.

 4) Much more unit test coverage  
 See the [unit tests](../blob/main/tests) for the py-vcon package  
 These are run as push [actions](../actions) as well  

 5) Support for **Diarization**  
 Deepgram supports diarization, or the identification of which speaker said what.  This allows us to give more information analysis so that it can be more specific with summaries, outlines, notes and action items.  In support of this we have added a new Vcon method: [get_dialog_text](../blob/main/vcon/README.md#get_dialog_text).  This method abstracts the dialog type (e.g. text, email voice recording) and retrieves the text for the dialog in segments for each speaker/party.  We are watch developments on **Whisper** so that we can add diarization support for it when its available.

 6) Support for ingesting **Google Meet** Recordings
 There is a new vcon CLI **add** option: [in-meet](../blob/main/vcon/bin/README.md#command-operation) for reading in Google Meet audio/video recordings and chat exchanges and converting them into a vCon.

 7) Support for ingesting **Zoom** Recordings
 There is a new vcon CLI **add** option: [in-zoom](../blob/main/vcon/bin/README.md#command-operation) for reading in Google Meet audio/video recordings and chat exchanges and converting them into a vCon.

 8) jq is now a Vcon method  
 The [jq method](../blob/main/vcon/README.md#jq) provides the JSON query capabilities of the [jq](https://jqlang.github.io/jq/manual/) command line interface

 9) Created Accessor Abstraction for Getting the Transcribe Analysis Object for a Given Dialog  
 This is provided through the **Vcon** method: [find_transcript_for_dialog](../blob/main/vcon/README.md#find_transcript_for_dialog)

 9) Don't Transcribe Dialogs that already have a Transcribe Analysis Object

 9) Transcribe FilterPlugins support input_dialogs Option  
 This allows specifying a subset of the dialogs to be transcribed.

 9) vcon CLI supports HTTP get and post  
 These provide an additional means of [input and output](../blob/main/vcon/bin/README.md#io-options) of a vCon to the CLI


## Bug Fixes

 1) Fixed handling of email Multipart Bodies in Dialog Objects

 2) Corrected product, vendor schema labeling of Whisper Transcribe Objects
