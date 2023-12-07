The basic functionality of this application has been implemented, but not perfected. 
What I'd like to do next:

- Find an easy and automated way for users to batch convert songs of GP and Rocksmith to an accessable, clean format (midi, json, ogg, jpg).
- Process techniques from the input like bends, slides, hammer ons, mutes, vibrato.
- Write these techniques per note / tick to the midi file or json. So far I've seen pitch bends written in midi files by tick which bloat the file enormously.
- Improve pitch detection on the audio processor.
- Implement chord detection, or at least detect the lowest note on it.
- Display the original tuning per song and hide the song if the tuning on the current instrument does not reach all notes?
- Add the option to listen to the input device, processed through basic effects (virtual guitar pedals).
- Add end user feedback to an html widget for when something goes wrong, so they don't require looking at the console.
- Automate loading / saving from the userdata folder when browsers support this better.
- Make a vertical visualizer for notes similar to rocksmith where notes come towards you, because I feel this would be much less exhausting on the eyes.
- Improve note readability. Currently notes can overlap and while increasing BassGuitarVisualizer.movePixelsPerSecond improves this, it also causes the track movement to appear more choppy.
- Interpolate widgets such as pitch detection / volume more smoothly for human readability, when 100% accuracy to the actual data from audioProcessor does not have the priority.
- Controls to pause / stop / revert / start at for the song player.
- Improved base visual design / theme pack.
- Support for more string instruments and variable string count.
- Addition of a short pause before a song intro so it doesn't start immediately.
- Ability to search / filter / favorite within the song list.
- Ability to make a playlist.