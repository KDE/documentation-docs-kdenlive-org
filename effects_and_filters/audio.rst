.. meta::
   :description: Mix audio in Kdenlive video editor
   :keywords: KDE, Kdenlive, timeline, audio mixer, multiple audio streams, audio recording, documentation, user manual, video editor, open source, free, learn, easy


.. metadata-placeholder

   :authors: - Eugen Mohr


   :license: Creative Commons License SA 4.0

.. _effects-audio_tools:

===========
Audio Tools
===========

Kdenlive has some tools for handling audio. Beside the audio spectrum viewer and some audio effects, you have following possibilities:

.. _audio_mixer:

Audio Mixer
~~~~~~~~~~~

.. .. versionadded:: 19.12.0
.. .. versionchanged:: 22.08
.. .. versionchanged:: 25.08 Revamp audio mixer and levels
.. .. versionadded:: 25.12 Clipping indicator added
.. .. versionadded:: 26.08 Add Shift+Click for additive soloing 


.. figure:: /images/user_interface/effects_and_filter-audio_mixer-2512.webp
   
The audio mixer has following functions for each channel:

:1:	Channel number (audio track number or name) and Master channel
:2:	Mute an audio channel
:3:	Solo an audio channel. Single click for exclusive solo an audio channel. Use :kbd:`Shift+Click` for additive soloing.
:4:	:ref:`Record audio <audio-recording>` directly on the track of the related audio channel
:5:	Opens the effect stack of the related audio channel
:6:   Toggles the audio track controls on and off
:7:	Change the balance of the audio channel. You can use the slider or enter values.
:8:	Adjustment of the volume.   

      Reset value to default by either clicking with the :kbd:`MMB`\ [1]_ or :kbd:`RMB`\ [1]_ on the slider or level.
:9:   :kbd:`RMB`\ [1]_ shows the menu where you can adjust the audio level appearance. These settings control the level appearance on clip and project monitor simultaneously.
:10:  Hovering over the level shows the dB value of each channel
:11:  Clipping indicator: Once a signal hits 0dB or higher a red dot appears and stays above the 0dB. The indicator resets after a couple of seconds (4-5sec) when the level doesn't hit 0dB anymore.

.. figure:: /images/user_interface/effects_and_filter-monitor_level-2508.webp
   
   Monitor level. When 6 channels are playing, the dB values are hidden.

Monitors. If you have more than two audio channels, the audio dB value is not shown (ticks will still be shown). Hover over the widget and it shows the meter and the dB value per channel.


Multiple Audio Streams
~~~~~~~~~~~~~~~~~~~~~~

.. .. versionadded:: 20.08.0

Multiple audio streams of a video clip. In clip properties on the tab audio you can adjust and manipulate each audio stream. For more details see the chapter :ref:`audio_properties`
  
.. _audio-recording:

Audio Recording
~~~~~~~~~~~~~~~

.. .. versionchanged:: 22.08

.. figure:: /images/kdenlive2405_show-record-controls.webp
   :align: left
   
.. rst-class:: clear-both

Right click the track head and enable :guilabel:`Show Record Controls` or pressing the :guilabel:`Mic` button in the mixers (number 4 in above picture) displays the track head record control which get colorized. It's now in audio monitoring mode (levels show mic input and volume slider selects the mic level).


.. figure:: /images/audio-record.png
   
.. rst-class:: clear-both

While recording you see a live waveform appearing on timeline.


.. figure:: /images/audio-countdown.png
   :width: 40%
   
   Disable countdown see :ref:`Configure Capture Audio <configure_capture_audio>` settings

.. .. versionchanged:. 24.05

**Recording while timeline is playing** 

- Hit :kbd:`spacebar` to start timeline playback when monitoring.

- Press :kbd:`r` or click the :guilabel:`record` button will pause timeline playback. :kbd:`Spacebar` start recording.

**Direct recording** 

- *Start record:* press :kbd:`R` or click the |media-record|\ :guilabel:`Record` button on the track head. A countdown start in project monitor (disable countdown see :ref:`Configure Capture Audio <configure_capture_audio>` settings).

- *Pause:* press :kbd:`Spacebar`

- *To resume:* press :kbd:`Spacebar` again

- *Stop record:* press :kbd:`ESC` or click the |media-record|\ :guilabel:`Record` button in the track head. The audio clip gets added in the timeline and project bin.

After the recording is finished the audio file gets created and stored in the project bin or :doc:`folder you have defined </project_and_asset_management/capturing_audio>`. The "focus" is still on the timeline. You can continue to use keyboard shortcuts to move around the newly inserted recording, like jumping to the end of it or the beginning, or the next clip.


.. _audio-autoduck:

Autoduck
~~~~~~~~

Autoducking is a function to reduce the volume of an audio track (for example with ambient music or sound) while another audio track has sound (for example a voice over or an interview).

Autoduck is implemented in Kdenlive as a :term:`composition`. Therefore, you will not find it in effects but in the :ref:`compositions widget <view-compositions>`.

.. figure:: /images/effects_and_compositions/composition-autoduck-2612.webp
   :width: 500px
   :figwidth: 500px

:1: Parameters for Autoducking

   :guilabel:`Ducking Threshold`: The level in :abbr:`dB(decibel)` that triggers the ducking

   :guilabel:`Ducking Attenuation`: The level in dB by which the volume of ducked audio is lowered

   :guilabel:`Ducking Fade In`: The time in :abbr:`ms(milliseconds)` for the volume to be lowered to the attenuated level

   :guilabel:`Ducking Fade Out`: The time in ms for the volume to be increased back to the un-attenuated level

:2: The composition goes to the audio clip that is to be ducked

:3: This is the :ref:`Audio Spectrum <view-audio_spectrum>`. It is recommended to turn this on or switch to the :doc:`Audio layout </user_interface/workspace_layouts>` to better control the ducking parameters.

.. rst-class:: clear-both


----

.. [1] :kbd:`MMB` = Middle Mouse Button (mouse wheel pressed), :kbd:`RMB` = Right Mouse Button
