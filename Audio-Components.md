# `AudioRecorder.jsx`

The audio recording button component can be found here:
<https://github.com/TeamRocket2016/BartenderReact/blob/master/ui/AudioRecorder.jsx>

It displays the button and stores the current recording until the recording stops, at which point it calls
`saveRecording()` which triggers a behavior in an ancestor component.

# `LandingPage.jsx`

The `ChatStateContainer` component, which handles HTTP calls to the back-end. 

The [`saveRecording`](https://github.com/TeamRocket2016/BartenderReact/blob/master/ui/LandingPage.jsx#L87)
function is called by the `AudioRecorder` object when an ongoing recording is stopped. This function then
POSTs the audio recording to the back-end and waits for a reply from the back-end containing the transcript.

The transcript is then treated as a message typed into the chat box by the end user.

The [`getSpeech`](https://github.com/TeamRocket2016/BartenderReact/blob/master/ui/LandingPage.jsx#L35)
function is used to play text-to-speech messages. It sends a POST to the back-end and expects in reply
a URL to a temporarily cached audio file. The function then creates an audio object pointed at the temporary
URL and plays it. 