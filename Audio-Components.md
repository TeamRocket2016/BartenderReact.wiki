# Comptability

## Known Working

- Firefox 49.0.2
  - macOS Sierra 10.12.1 (16B2555)

## Known Incompatible

- Safari 10.0.1 (12602.2.14.0.7)

# How to Use

1. Go to <https://cognitive-bartender.mybluemix.net/#/>
2. Accept the request to share microphone
3. Click the blue person icon at the bottom left of the browser window
4. Wait for the blue person to turn red, then speak
5. Click the red person when done
6. Wait a few seconds for the result to show up

# Relevant Front-End Source Code

## `AudioRecorder.jsx`

The audio recording button component can be found here:
<https://github.com/TeamRocket2016/BartenderReact/blob/master/ui/AudioRecorder.jsx>

It displays the button and stores the current recording until the recording stops, at which point it calls
`saveRecording()` which triggers a behavior in an ancestor component.

## `LandingPage.jsx`

The `ChatStateContainer` component, which handles HTTP calls to the back-end. 

The [`saveRecording`](https://github.com/TeamRocket2016/BartenderReact/blob/master/ui/LandingPage.jsx#L87)
function is called by the `AudioRecorder` object when an ongoing recording is stopped. This function then
POSTs the audio recording to the back-end and waits for a reply from the back-end containing the transcript.

The transcript is then treated as a message typed into the chat box by the end user.

The [`getSpeech`](https://github.com/TeamRocket2016/BartenderReact/blob/master/ui/LandingPage.jsx#L35)
function is used to play text-to-speech messages. It sends a POST to the back-end and expects in reply
a URL to a temporarily cached audio file. The function then creates an audio object pointed at the temporary
URL and plays it. 

# Relevant Back-End Source Code

## [`speech.js`](https://github.com/TeamRocket2016/BartenderNode/blob/164e655c3ac77c313bacd7644861afdd06440a12/api/speech.js)

Calls and initializes the Bluemix NodeJS SDK Speech2Text and Text2Speech functions.

## [`index.js`](https://github.com/TeamRocket2016/BartenderNode/blob/164e655c3ac77c313bacd7644861afdd06440a12/api/index.js#L34)

Contains ExpressJS callbacks for piping audio to/from Bluemix API. 