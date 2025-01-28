Quick note: remember that, as of now, XController reads MIDI ControllerChange (CC) data, not NoteOn events or velocity. So make sure the data you are sending is CC protocol.

# MIDI physical controllers
XController can easily be paired to a MIDI controller by simply selecting it in the [MIDI Inputs] dropdown. You can then assign the desired channel input for each track in the [In] numberbox.
* If the controller is not showing up in the dropdown list, make sure you have its drivers installed and try restarting XController.
* If the controller is detected but clicking it doesn't connect it to XController, the software might perceive it as being busy, this meaning another app (probably a DAW) is using it. Try disabling it temporarily from the DAW's inputs. You can also try first pairing it to XController and then to the DAW.

# Virtual MIDI ports
A powerful use of XController is to connect the DMX tracks to external pre-programmed MIDI data. This is perfect to sync DMX control to music tracks played in realtime during a live performance. For example, you could program the MIDI CC values in a DAW's MIDI track and send it to a virtual port that XController will then reinterpret into DMX data.

## Mac OSX
For Mac users, there's plenty of tutorials on how to create an IAC driver, a virtual MIDI port that can both send and receive MIDI data.

## Windows
Although there's no built in support to do this, I found the easiest way to do it is by using [loopMIDI by Tobias Erichsen](https://www.tobias-erichsen.de/software/loopmidi.html). With it you can quickly create a named virtual MIDI port that XController will detect.