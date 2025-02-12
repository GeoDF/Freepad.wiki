# Welcome to the Freepad wiki !

Freepad is a free editor for Akai LPD8 MIDI pads controller. It read and send programs to the LPD8, give a visual feedback, and optionally show MIDI messages.

![freepad_01](https://github.com/user-attachments/assets/62752fd6-effc-4342-a458-6d458fc9e8e9)

The screenshot above shows Freepad receiving two notes from LPD8, and you can notice that the knob K8 control change have the focus.

Freepad is written with PyQT. Source code is published here. Releases will come later.


***


Features:

    Virtual pad : send MIDI notes and control change messages.
    Get and send programs from and to your LPD8.
    Load and save programs from and to your computer (with instruments names).
    Show MIDI messages sent by LPD8.
    Display a visual feedback.
    Display instrument names corresponding to notes in drum kits.
    switch automatically betwwen the virtual pad mode and the editor mode when you plug/unplug your LPD8.

IMPORTANT NOTES: the LPD8 pad device have 4 programs, and the computer is not advised when you change the program used on your LPD8 with its "Program" button. Then, Freepad cannot guess anymore which pad or knob send which note or control change message. In the same way, when you change the note associated to a pad in Freepad, you loose the synchornisation with the LPD8 until you press "Send" or "Send to RAM". And if you set the same note for two or more pads or the same control change to two or more knobs, Freepad cannot guess which pad or knob is used. In such cases, a warning message is briefly displayed. Sending a program to the LPD8, getting one, or loading a program from your computer restore the synchronisation.

The LPD8 MK2 is NOT SUPPORTED yet.

