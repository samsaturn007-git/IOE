# IOE · Smart Mirror

A React dashboard for a portrait display. Time, weather and tasks sit above a central voice control. A music visualizer and news panel sit along the lower edge, leaving much of the mirror clear.

<p align="center">
  <img src="docs/screenshots/mirror.png" width="66%" alt="Dark portrait smart mirror with forecast, tasks, music, clock and voice interface">
</p>

*Local browser preview with sample tasks, fallback content and simulated microphone access.*

## Inside the display

- [App.js](src/App.js) arranges the widgets. The [responsive scale hook](src/hooks/useResponsiveScale.js) and [size control](src/components/SizeController.js) support different display sizes.
- [VoiceAssistant](src/components/VoiceAssistant.js) handles microphone permissions and recognition. Follow its interaction with the [music player](src/components/MusicPlayer.js).
- [TodoListSimple](src/components/TodoListSimple.js) refreshes tasks from Todoist. [Weather](src/components/Weather.js) and [News](src/components/News.js) manage their own content.

## Local preview

```sh
npm ci
npm start
```

Use a browser with speech recognition support and allow microphone access only if you want to test voice input. External widgets may display fallback content or a configuration message.

See [.env.example](.env.example) for provider names. React embeds `REACT_APP_` variables in the client bundle. Keep personal Todoist tokens and private API keys out of browser builds. A shared installation needs a server-side integration for those requests.
