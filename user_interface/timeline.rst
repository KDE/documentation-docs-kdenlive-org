.. meta::
   :description: Timeline, central part of Kdenlive video editor
   :keywords: KDE, Kdenlive, timeline, track, configure, navigation, working, documentation, user manual, video editor, open source, free, learn, easy

.. metadata-placeholder

   :authors: - Annew (https://userbase.kde.org/User:Annew)
             - Claus Christensen
             - Yuri Chornoivan
             - Jean-Baptiste Mardelle <jb@kdenlive.org>
             - Ttguy (https://userbase.kde.org/User:Ttguy)
             - Bushuev (https://userbase.kde.org/User:Bushuev)
             - Jack (https://userbase.kde.org/User:Jack)
             - Roger (https://userbase.kde.org/User:Roger)
             - Carl Schwan <carl@carlschwan.eu>
             - Eugen Mohr
             - Tenzen (https://userbase.kde.org/User:Tenzen)

   :license: Creative Commons License SA 4.0


.. _timeline:

Timeline
========

The timeline is the central part of **Kdenlive**. It is made of four different areas:

.. figure:: /images/kdenlive_timeline.webp
  :width: 900px
  :align: left
  

.. rst-class:: clear-both

.. _timeline_areas:

Timeline Areas
--------------

:1:  **Timeline**. This is the area where you drop your clips to the various tracks. It shows the clips with or without thumbnails, with or without the audio frequency curve, with or without clip names and other info, transitions and compositions, as well as the markers, timeline markers and keyframes (if any). All this can be toggled in the :ref:`status bar <status_bar>`.

:2: **Timeline ruler**. This area shows the time in hh:mm:ss:ff notation. It also shows the current zone (if defined) and the preview render zones and their respective render status. A more detailed description can be found :ref:`further down here <timeline_ruler>`. Left-clicking in the timeline ruler will move the :ref:`timeline` and seek to that position. For the right-click menu see the :ref:`detailed description <timeline_ruler_right-click_menu>`.

:3: **Timeline Toolbar** - This is an important area where the tools for working with the clips in the timeline are easily accessible. Feel free to adjust the timeline toolbar to accommodate your workflow. For details how to do that refer to the section about toolbar configuration.

:4: **Track Header**. This area displays track header data like track type (V for video, A for audio), track number, with your without track effects, hidden or muted, locked or unlocked, and an optional track name. Each track can be adjusted in height individually as well as expanded or collapsed. A more detailed description can be found :ref:`further down here <track_header>`. For the right-click menu see the detailed section.


Timeline
--------

.. _zoombars:

Zoombars
~~~~~~~~

.. .. versionadded:: 21.04.0

.. container:: clear-both

   .. figure:: /images/Zoom-bar.gif
      :align: left 
      
   Besides the availability of zoombars in the monitor and keyframe scroll bars, zoombars are now available in the timeline as well. You can easily zoom in/out in the timeline by dragging the edges of the timeline scrollbar. (Vertical zoombars coming soon.) Recommend playing this video in full-screen mode.



Scrolling and Panning
~~~~~~~~~~~~~~~~~~~~~

**Scrolling the timeline**

   Dragging the horizontally or vertically zoombar with the :kbd:`LMB`.
   
   Or inside the timeline horizontally with the :kbd:`MW` and vertically with :kbd:`Shift+MW` (you can invert this behavior in the :doc:`Timeline settings </getting_started/configure_kdenlive/configuration_timeline>`).

**Panning continuously the timeline**

   Either with :kbd:`Ctrl+LMB` or holding down the :kbd:`MMB` and dragging the timeline left or right. 


.. _keybinding_info:

Key binding information
~~~~~~~~~~~~~~~~~~~~~~~

.. .. versionadded:: 21.04.0

.. container:: clear-both

   .. figure:: /images/Context-and-keybinds.gif
      :align: left 
      
   Key binding info has been added on the left while context item information has been moved to the right of the :ref:`status_bar`. Recommend playing this video in full-screen mode.

.. _timeline_visuals:

Timeline visuals
~~~~~~~~~~~~~~~~

.. .. versionadded:: 21.04.0

The timeline got a visual overhaul with more and better looking timeline marker/marker colors, the timeline marker have been moved above the timeline ruler while preview and zone bars have been moved below.

.. figure:: /images/timeline-overhaul.png
   
Before (above) and after (below)

.. rst-class:: clear-both


.. _splitAV:

Split Audio/Video
~~~~~~~~~~~~~~~~~

.. .. versionadded:: 19.04.0

.. figure:: /images/splitAV.gif
   
The way timeline tracks work has changed. Each track is now either audio or video, and will only accept audio and video clips respectively. When dragging an AV clip from the project bin to the timeline the clip will be automatically split with the video part going on a video track, and the audio part on an audio track.

The separation of audio/video is important for implementing :ref:`same-track-transitions <same_track_transition>`.

.. figure:: /images/cutting_and_assembling/timeline-adding_missing_audio_tracks-2612.webp
   :align: left

If there are not enough audio tracks available to insert a clip with an audio stream, Kdenlive will prompt you to create the required number of audio tracks or a custom number of tracks.

.. rst-class:: clear-both


.. _timeline_cursor:

Timeline Cursor/Position Caret/Playhead
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. container:: clear-both

   .. figure:: /images/kdenlive_timeline_playhead.png
      :width: 360px
      :figwidth: 360px
      :align: left
      
   This indicates the position we are displaying in the :ref:`ui-monitors`. You can scroll the position by dragging the Timeline cursor (a.k.a Position Caret or Playhead).

   The playhead can snap to editing points by holding :kbd:`Alt` while dragging the playhead.

.. rst-class:: clear-both

.. .. versionadded:: 26.04 fixed centered playhead

A fixed centered playhead can be enabled in :menuselection:`Settings --> Configure Kdenlive --> Timeline` :guilabel:`Fixed centered playhead`. When enabled, the playhead remains locked at the center of the timeline view while the timeline content scrolls smoothly beneath it during playback, scrubbing, and seeking.    

.. .. versionadded:: 26.8 Return playhead to start position on stop

A playhead return to the position where playback has started can be enabled in :menuselection:`Settings --> Configure Kdenlive --> Timeline` :guilabel:`Return playhead to start position on stop`. When enabled, the playhead will return to the position where playback has started when playback is stopped. This is useful for previewing a specific section of your project without losing your place in the timeline.

.. rst-class:: clear-both

.. _keyboard_navigation:

Keyboard Navigation
~~~~~~~~~~~~~~~~~~~

.. .. versionadded:: 19.04.0

You now have the possibility to move clips and compositions with your keyboard. To do it, select a clip in the timeline and use the :guilabel:`Grab Current Item` function from the :menuselection:`Menu --> Sequence` menu or use the default shortcut of :kbd:`Shift+G`.

.. figure:: /images/shift-g.gif
   
You can then move the item with the arrow keys.

Keyframes can also be moved individually. Just click on a keyframe in the timeline, then move it :kbd:`Left` or :kbd:`Right`, change its value with :kbd:`+` and :kbd:`-`. Use :kbd:`Alt+arrow` to go to another keyframe.

.. figure:: /images/moving-keyframes.gif
   
.. _keyframe_handling:

Keyframe handling
~~~~~~~~~~~~~~~~~

.. .. versionadded:: 19.04.0

.. figure:: /images/keyframe-improvements.gif
   
* Add a new keyframe by double clicking in timeline.
* You can move a keyframe without altering its value by using the vertical line that appears when you are above or below a keyframe.
* Remove a keyframe by dragging it far above or below the clip limits.


.. _disable-enable_clip_stack:

Disable/enable effect stack of a clip
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. .. versionadded:: 24.02

Clip stack can be enabled/disabled by clicking on the effect.

.. figure:: /images/effects_and_compositions/kdenlive2402_effects-effect_stack_disabled.webp
   :align: left
   :width: 400px
   
   Kdenlive Effect Stack disabled by click on the effect of a clip

.. rst-class:: clear-both

.. see :ref:`effect_stack_functions`


.. _disable_clips:

Disabling individual clips
~~~~~~~~~~~~~~~~~~~~~~~~~~

.. .. versionadded:: 19.04.0

.. container:: clear-both

   .. figure:: /images/Disabling_individual_clips.png
      :align: left
      
   Individual clips can be disabled while still in the timeline but with no audio and no video – (works for all clip types). Right-click on the clip and choose :guilabel:`Disable clip` or :guilabel:`Enable clip`.

.. rst-class:: clear-both


.. _toggle_sequence_tabs:

Toggle between sequence tabs
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. .. versionadded:: 19.08

 .. figure:: /images/user_interface/toggle_between_sequence_tabs.gif
    
With following keyboard shortcuts you can toggle between sequence tabs:

Go to next sequence :kbd:`Ctrl+Tab`

Go to previous sequence :kbd:`Ctrl+Shift+Tab`


.. _timeline_ruler:

Timeline Ruler
--------------

The timeline ruler shows the timecode information in the notation of hh:mm:ss:ff (default) or in frames. It displays the currently defined timeline zone (1) and the preview render zone (2) and its respective rendering status (red: not yet rendered; yellow: being rendered; green: finished).

.. figure:: /images/kdenlive_timeline_ruler.webp
   
The timeline zone can be moved by dragging the square in the middle, and sized by either dragging the left or right edge or by positioning the playhead in the timeline and pressing :kbd:`I` or :kbd:`O` to set in-point and out-point, respectively.
For more detailed information on preview render please refer to this section of the documentation.

.. figure:: /images/Kdenlive_timeline_ruler_context-menu.png
   :width: 450px
   
Right click into the timeline ruler opens the context menu and allows you to:

  * :ref:`Manipulate timeline markers <guides>`
  * :term:`Set Zone In/Out <zone>`
  * :doc:`Add Project Notes </project_and_asset_management/project_notes>`
  * :ref:`Add Subtitle <effects-subtitles>`


.. _timeline_toolbar:

Timeline Toolbar
----------------

The timeline toolbar controls various aspects of the editor. It can be configured to accommodate your workflow (see :ref:`Configuring the Toolbars <configuring_the_toolbars>` for more details).

.. figure:: /images/kdenlive_timeline_toolbar.webp
   :width: 900px

This is a quick overview of the main sections of the toolbar. A more detailed description can be found in the :ref:`timeline_toolbar3` section of this documentation.

:1: Enable track compositing and switching split view of audio and video (see :ref:`layout_modes`)

:2: Selects the editing mode: Normal, Overwrite, Insert (see :ref:`timeline_edit_modes`)

:3: Edit Tools: Selection Tool, Razor Tool, Spacer Tool, Slip Tool, Ripple Tool (see :ref:`timeline_edit_tools`)

:4: Clip and Zone Tools: Mix Clips, Insert Clip Zone in Timeline, Overwrite Clip Zone in Timeline, Extract Timeline Zone, Lift Timeline Zone, Expand Clip (see also :ref:`3-point editing <three_point_editing>`)

:5: Preview Render Tools - Start/Stop Render, Open Preview Render Options Dialog, Add Preview Render Zone, Delete All Preview Render Zones

:6: Toggle Audio Mixer Widget

:7: Status Bar icons (in lieu of the status bar which can be switched off in the View menu)*

\* Please note this is a customized version of the timeline toolbar and the section #7 is not part of the default toolbar


.. _tracks:

Tracks
------

The timeline is made of tracks. There are two kinds of tracks: audio and video. The number of tracks is defined when creating a new project in the :doc:`project settings </project_and_asset_management/project_settings/general_settings>`. Adding a clip to the timeline can be achieved by dragging it from the :doc:`project bin </project_and_asset_management/project_bin>` or the :ref:`ui-monitors`.

.. _track_header:

Track Header
~~~~~~~~~~~~

.. .. versionadded:: 25.04 Zoom Audio Waveforms 
.. .. versionadded:: 25.08 Hide all tracks Shift+Ctrl+H
.. .. versionchanged:: 25.12 move Zoom Audio Waveforms to status bar


This area shows some options for a track:

.. container:: clear-both

   .. figure:: /images/timeline_track-header_2512.webp
      :width: 230px
      :figwidth: 230px
      :align: left
         
   
   :1: |go-down| Expand/collapse the track. :kbd:`Shift+LMB` to expand/collapse all tracks of the same type.
   
   :2: Track name. Click on it to enter or change the name of the track.
   
   :3: Track type and track number
   
   :4: Track control icons. Use them to:
   
     + Lock the track |kdenlive-lock| which will prevent adding clips, removing clips, or moving of clips on the timeline;  
     + Mute the track |audio-volume-muted| (audio tracks only) :kbd:`Ctrl+Shift+H`
     + Hide video |kdenlive-hide-video| from this track :kbd:`Ctrl+Shift+H`; and,  
     + Enable/Disable track effects |tools-wizard| allows you to enable or disable the effects applied to the track.
   
:kbd:`arrow up/down` goes to the next track

.. rst-class:: clear-both


.. _configurable_tracks:

Track Right-Click Menu
~~~~~~~~~~~~~~~~~~~~~~

.. ..versionadded:: 19.04.0
   ..versionadded:: 26.08 Add timeline range marker at gaps between clips
   ..versionadded:: 26.12 Add Select All in Current Track


.. rubric:: Video Track

.. figure:: /images/user_interface/timeline-video_track_right_click-2612.webp
   :align: left

:guilabel:`Insert Track` see :ref:`adding_tracks` for more details.

:guilabel:`Delete Track` see :ref:`deleting_tracks` for more details.

:guilabel:`Move Track Up` or :guilabel:`Move Track Down` see :ref:`reordering_tracks` for more details.

:guilabel:`Fit all Tracks in View` see :ref:`fit_tracks_to_view_height` for more details.

:guilabel:`Identify Gaps` see :ref:`identify_timeline_gaps` for more details.

:guilabel:`Thumbnails` you can either show the :guilabel:`In Frame`, the :guilabel:`In/Out Frames`, :guilabel:`All Frames`, or :guilabel:`No Thumbnails` (for how to change the colors, see :ref:`Configure Clip Colors <configure_clip_colors>`).


.. rubric:: Audio Track

.. figure:: /images/user_interface/timeline-audio_track_right_click-2612.webp
   :align: left

:guilabel:`Insert Track` see :ref:`adding_tracks` for more details.

:guilabel:`Delete Track` see :ref:`deleting_tracks` for more details.

:guilabel:`Move Track Up` or :guilabel:`Move Track Down` see :ref:`reordering_tracks` for more details.

:guilabel:`Fit all Tracks in View` see :ref:`fit_tracks_to_view_height` for more details.
   
:guilabel:`Show Record Controls` to record audio directly into the track. More details see :ref:`audio-recording`.
   
:guilabel:`Separate Channels` to see each channel of an audio track (i.e stereo, 5.1)
   
:guilabel:`Normalize Audio Thumbnails` maximize the audio level peak to -3dB.

:guilabel:`Identify Gaps` see :ref:`identify_timeline_gaps` for more details.

.. rst-class:: clear-both


.. _adding_tracks:

Adding Tracks
~~~~~~~~~~~~~

In order to add a track, right-click anywhere in the track header area. In the **Add Track** dialog window specify what type of track, where and how many you want to insert.

.. container:: clear-both

   .. figure:: /images/kdenlive_timeline_add_track.webp
      :width: 400px
      :align: left
      
   You can specify the number of tracks for a new project in :menuselection:`Menu --> Settings --> Configure Kdenlive` in the :doc:`Project Defaults </getting_started/configure_kdenlive/configuration_project_defaults>` tab. 

.. rst-class:: clear-both


.. .. versionadded:: 26.08 reordering tracks

.. _reordering_tracks:

Reordering Tracks
~~~~~~~~~~~~~~~~~

Tracks can only be reordered between same type (audio or video). To reorder tracks, right-click anywhere 
in the track header area and select :guilabel:`Move Track Up` or :guilabel:`Move Track Down`. 
You can undo the reordering by using :kbd:`Ctrl+Z` or :menuselection:`Menu --> Edit --> Undo`.

Grouped clips are kept together when reordering tracks.

Compositions attached to a clip will be moved along with the clip but their settings will be changed to automatic. 
If a clip was switched to automatic or background, it remains unchanged.

.. container:: clear-both

   .. figure:: /images/timeline-reorder_tracks-2608.webp
            
      Reordering tracks: Use :guilabel:`Move Track Up` or :guilabel:`Move Track Down`

.. rst-class:: clear-both

You can still mix and split tracks by using :ref:`these functions <timeline_toolbar2>` in the timeline toolbar.


.. .. versionadded:: 26.08 Reordering tracksWarn before deleting tracks that contain clips

.. _deleting_tracks:

Deleting Tracks
~~~~~~~~~~~~~~~

In order to delete a track right-click anywhere in the track header area. In the **Delete Track** dialog window select the tracks you want to delete.
Kdenlive warns you if there are clips on the track to be deleted. You can still delete the track and all its clips or cancel the operation.

.. figure:: /images/timeline-delete-track-2608.webp


.. _resizing_tracks:

Resizing Tracks
~~~~~~~~~~~~~~~

.. .. versionadded:: 19.04.0

Tracks can be individually resized. Holding down :kbd:`Shift` makes all video or audio tracks change in height simultaneously.

.. figure:: /images/resize-tracks.gif
   

.. _fit_tracks_to_view_height:

Fit Tracks to view height
~~~~~~~~~~~~~~~~~~~~~~~~~

.. .. versionadded:: 23.08.0

All tracks height can be adjusted following the height of the timeline view.

.. figure:: /images/user_interface/Fit_all_tracks_to_view.gif
   

.. _reset_track_to_default_height:

Reset track to default height
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. .. versionadded:: 23.08.0

:kbd:`Shift+double-click` on the track divider resets the track back to its default height.

.. figure:: /images/user_interface/track_to_default_height.webp
   



.. _layout_modes:

Switching between mixed or split audio
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Switch live between two different layout modes (Mixed or Split).

.. figure:: /images/layout-modes.gif
   


.. _loop_playback:

Continuously loop playback
--------------------------

- Disable :guilabel:`Pause playback when seeking` in :doc:`Configure Timeline </getting_started/configure_kdenlive/configuration_timeline>` settings (:menuselection:`Menu --> Settings --> Configure Kdenlive --> Timeline`). 
- Make a timeline zone the length you like to loop.
- Loop Zone (:kbd:`Ctrl+Shift+Space`)


.. toctree::
   :maxdepth: 4


  
