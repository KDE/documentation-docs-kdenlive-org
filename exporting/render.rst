.. meta::
   :description: The Kdenlive User Manual
   :keywords: KDE, Kdenlive, documentation, user manual, video editor, open source, free, help, learn, render, render parameter, render zone, render multiple zone

.. metadata-placeholder

   :authors: - Annew (https://userbase.kde.org/User:Annew)
             - Claus Christensen
             - Yuri Chornoivan
             - Nikerabbit (https://userbase.kde.org/User:Nikerabbit)
             - Simon Eugster <simon.eu@gmail.com>
             - Jean-Baptiste Mardelle <jb@kdenlive.org>
             - Earl fx (https://userbase.kde.org/User:Earl fx)
             - Ttguy (https://userbase.kde.org/User:Ttguy)
             - Vincent Pinon <vpinon@kde.org>
             - Bushuev (https://userbase.kde.org/User:Bushuev)
             - Jessej (https://userbase.kde.org/User:Jessej)
             - Dbolton (https://userbase.kde.org/User:Dbolton)
             - Jack (https://userbase.kde.org/User:Jack)
             - Roger (https://userbase.kde.org/User:Roger)
             - KGHN (https://userbase.kde.org/User:KGHN)
             - Eugen Mohr
             - Bernd Jordan (https://discuss.kde.org/u/berndmj)

   :license: Creative Commons License SA 4.0


.. _render:

Rendering
=========

.. TODO:
   * How to choose the correct output format and bit rate? * What to do for rendering lossless, for an iPhone, or whatever? (Dropdown containing targets like lossless/HQ/player)


The rendering dialog is brought up by selecting |run-build|\ :guilabel:`Render` from the :menuselection:`Menu --> File --> Render`, or by the :kbd:`Ctrl+Enter` default keyboard shortcut.


Rendering Dialog
----------------

.. .. versionchanged:: 22.12
.. .. versionchanged:: 24.02
.. .. versionchanged:: 24.05
   

.. figure:: /images/exporting/rendering-render_dialog-2612.webp
   :width: 400px
   :figwidth: 400px
   :align: left

   Rendering dialog window

The rendering dialog window has three tabs: :guilabel:`Render Project` (**1**), :guilabel:`Job Queue` (**2**), and :guilabel:`Scripts` (**3**).

It allows you to either render directly to a file or generate a script for later :ref:`rendering in batch mode <rendering-batch_mode>`.

By default, :guilabel:`More Options` (**26**) is not selected but you need to tick the check box to see the other options (in the right half of the dialog window).

.. rst-class:: clear-both

:4: Enter the location in your file system where the video file will be stored. Click on |document-open| to open a file manager window for easier navigating your file system.

:5: There are five icons to manage :ref:`presets <rendering_preset_categories>`:
   
   |document-new| :ref:`Create new preset <manage_project_profiles>` - Opens the dialog to create a new preset based on the selected preset.

   |edit-download| :ref:`Download New Render Presets <download_new_render_profiles>` - Opens a window displaying user-created presets available from the KDE Store for download

   |document-save-as| Save Current Preset as :ref:`New Custom Preset <manage_project_profiles>` - Copies the selected preset and opens the dialog to modify this preset (will be saved under a new name)

   |document-edit| :ref:`Edit Preset <manage_project_profiles>`- Opens the dialog to modify the preset (only available for custom or downloaded presets)

   |edit-delete| - Delete preset (only for custom or downloaded presets)

:6-13: See chapter :ref:`Video <rendering-more_options-video>` below

:14: See chapter :ref:`Audio <rendering-more_options-audio>` below

:15: See chapter :ref:`Custom Quality <rendering-more_options-custom_quality>` below

:16: See chapter :ref:`Encoder <rendering-more_options-encoder>` below

:17: See chapter :ref:`Parallel Processing <render-more_options_parallel_processing>` below

:18-24: See chapter :ref:`Other Options <render-more_options_other_options>` below

:25: This shows the MLT commands and parameters based on the settings you made

.. rst-class:: clear-both

.. _rendering-project_zones:

.. rubric:: Full Project, Selected Zone, or Guide Zone

You can render the entire project (default), just the current timeline zone, or use the Markers to define what part(s) of the project will be rendered.

.. figure:: /images/exporting/rendering-render_dialog_2-2612.webp
   :width: 400px
   :figwidth: 400px
   :align: left

   Rendering dialog window with Marker Zone selected for illustrational purposes

* :guilabel:`Full project` - Render the entire project (default)

* :guilabel:`Selected zone` - Render only the defined timeline zone

* :guilabel:`Marker Zone` - Render only the zone defined by two selected timeline marker

* :guilabel:`Markers Multi-Export` - Render individual files for the zones defined by the timeline marker. If you choose this option, script generation is not possible.

* :guilabel:`More Options` - Folds out the dialog window to display more (advanced) options

* :guilabel:`Rendered File Length` - The length of the actual project selection when rendered

* :guilabel:`Render to File` - Click to start the rendering and file creation

* :guilabel:`Generate Script` - Click to just generate a script for later (batch) processing. See the chapter about :ref:`rendering-batch_mode`.

.. rst-class:: clear-both

.. _rendering-master_mute_warning:

If the :ref:`Master audio <audio_mixer>` is set to **mute** and you want to render the project with audio, a warning message is displayed.

.. figure:: /images/exporting/rendering-warning_master_mute-2612.webp

Select :guilabel:`Render` to continue rendering without an audio track. Select :guilabel:`Cancel` to abort rendering and make corrections.


.. _rendering_preset_categories:

Rendering Preset Categories
---------------------------

**Kdenlive** offers many different rendering presets to choose from. They are grouped into categories.

.. figure:: /images/exporting/render_rendering-presets_2512.webp
   :scale: 77%
   :align: left

   Kdenlive Rendering Presets/Profiles

* **Audio only** - AC3, ALAC, FLAC, MP3, OGG, WAV

* **10 Bit** [3]_ - AV1, DNxHR-HQ, ProRes 422, ProRes 444, ProRes HQ, SVT-AV1, x261-high10, x265-main10

* **Video with Alpha** - Alpha MOV, Alpha VP8, Alpha VP9, Ut Video

* **Images sequence** - BMP, DPX, GIF, JPEG, PNG, PPM, TGA, TIFF, webp

* **Lossless/HQ** - FFV1 (ffva+flac), H.264 (libx264+aac), HuffYUV (huffyuv+flac), Ut Video (utvideo+pcm_s24le)

* **Generic (HD for web, mobile devices ...)** - GIF High Quality, MP4-H264/AAC, MPEG-2, WebM-VP8/Vorbis (libre)

* **Ultra-High Definition (4K)** - MP4-H265 (HEVC), WebM-AV1/Opus (libre), WebM-VP9/Opus (libre)

* **Old-TV definition (DVD...)** - MPEG4-ASP/MP3 (DivX compatible), VOB (DVD), Windows Media Player

* **Hardware Accelerated (experimental)** - NVENC AV1 VR, NVENC H264 ABR, NVENC H264 VBR, NVENC H265 ABR, NVENC H265 ABR 10 bit [3]_, VAAPI AMD H264, VAAPI Intel H264, VideoToolbox H264 ABR, VideoToolbox H265 ABR

Click on |edit-download| to download more presets created by Kdenlive users. For more details about creating your own presets refer to the :ref:`Project Profiles <manage_project_profiles>` section of the documentation.

See also the :doc:`Render Profile Parameter </tips_and_tricks/useful_info/render_profile_parameters>` section for more details about the various settings in the presets.

.. rst-class:: clear-both


Full Project
------------

:guilabel:`Full Project` radio button is the default setting. **Kdenlive** renders from the start of the first clip until the end of the last clip in the timeline.


.. _rendering-selected_zone:

Selected Zone
-------------

:guilabel:`Selected Zone` radio button selected, **Kdenlive** will only render that portion of the project which has a selected zone created for it. See :ref:`ui-monitors`.


Marker Zone
-----------

:guilabel:`Marker zone` radio button makes use of :ref:`guides` to define a region of the project that is to be rendered. For more details refer to the :ref:`rendering-guides` section of the documentation.


Markers Multi-Export
--------------------

:guilabel:`Markers Multi-Export` radio button makes use of :ref:`guides` categories to be rendered. For more details refer to the :ref:`rendering-multi_export` section of the documentation.


.. _rendering-more_options:

More Options
------------

.. _rendering-more_options-video:

Video
~~~~~

Check this box to get a video track in the rendered file.

.. ..versionchanged:: 24.05
   ..versionchanged:: 26.12 Inline text, no screenshots for parameter options
   ..versionadded:: 24.02 Interpolation, Deinterlacer
   ..versionadded:: 24.05 Aspect Ratio
   

.. figure:: /images/exporting/rendering-render_dialog_video-2612.webp
   :align: left

   Rendering options for video

.. rst-class:: clear-both

:6: Enable video stream output. By default this is on, of course, but you can switch it off if you want to just export an audio stream. If you select one of the **Audio only** presets, the preset will switch this off.

:7: Set the interpolation method to be used. There is a trade-off between quality and speed. Available options are:

   **Nearest (fast)**: Assigns the value of the closest known point. Very fast and good for categorical data or grids, but produces a blocky, step-like result.

   **Bilinear (good)**:  Connects adjacent points with straight lines (or planes/volumes in higher dimensions). Fast and simple, though slopes change abruptly at data points.

   **Bicubic (better)**: Also a good choice  for smooth downscaling, real-time encoding, or noisy/compressed source footage.

   **Lanczos (best)**: Good for sharp upscaling (e.g. blowing up clean footage from 1080p to 4K) and fine detail preservation

:8: Choose which Deinterlacer to use. Kdenlive recognizes :term:`interlaced` footage and only deinterlaces that. Available options are:

   **One Field (fast, half vertical solution)**: Drops one entire field, effectively halfing the resolution. Fastest method completely eliminating combing but you lose 50% of your vertical resolution and detail.

   **Linear Blend (fast)**: Averages the odd and even fields together (or fills missing lines by averaging the lines immediately below and above them). May create noticeable ghosting / double-exposure lines for fast-moving objects.

   **YADIF - temporal only (good)**: A faster variant of :abbr:`YADIF(Yet Another Deinterlacing Filter)` skipping the spatial edge-checking step and relying strictly on temporal checks (hence the name) across adjacent fields. Can leave behind minor residual combing or stair-stepping on fast-moving diagonals.

   **YADIF (better)**: If speed is your top priority, use :abbr:`YADIF(Yet Another Deinterlacing Filter)` over :abbr:`BWDIF(Bob Weaver Deinterlacing Filter)`

   **BWDIF (best)**: Produces the cleanest edges and smoothest motion with minimal artifacts. Recommended for almost all general footage.

:9: When there are no effects, transitions, compositions, or blend modes used in the project, you can use this to render at 10-bit color depth. There are a few effects available that preserve 10/12-bit color depth, though. They are marked with |color-management| in the effect documentation and can be filtered in the :ref:`Effects <effects-effects_tab>` widget.

:10: For a quick test render you can choose to render at the same resolution set for the project monitor

:11: If you want top render your project at different dimensions, you can enable :guilabel:`Rescale` and enter the new dimensions. Please note the dimensions must be multiples of 2.

:12: You can use one of the following overlays in your video:

   **Timecode**

   **Timecode Non Drop Frame**

   **Frame Number**

:13: You can change the aspect ratio of the rendered video. This can be useful to see how it looks in a vertical orientation. Please note that Kdenlive will crop the video either on the sides (for vertical) or at the top or bottom (for horizontal) and scale the video so that it fills the entire screen.


.. ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
   Replaced this section with inline text above and no screenshots of available values

   .. ..versionadded: 24.02

   .. figure:: /images/exporting/kdenlive2402_rendering-video_interpolation.webp
      :align: right

      Interpolation

   :guilabel:`Interpolation` - Allow setting the default interpolation method for scaling operations on rendering

   * Nearest-neighbour interpolation: Sharp but highly aliasing. 
   * Bilinear interpolation: Fast and low quality. Reduces contrast. 
   * Bicubic interpolation: Slower then Bilinear but better results.
   * Lanzcos interpolation: Provides the best result for scaling

   .. rst-class:: clear-both

   |

   .. ..versionadded: 24.02

   .. figure:: /images/exporting/kdenlive2402_rendering-video_deinterlacer.webp
      :align: right

      Deinterlacer

   :guilabel:`Deinterlacer` - Allow setting different deinterlacing algorithm method for interlaced footage on rendering

   * One-Field: Render only one field so the rendered result is half in size.
   * Linear blend: Render each half-picture like a full picture with linear interpolation: instead of rendering each line twice, line 2 is created as the average of line 1 and 3, etc. 
   * YADIF - temporal only: Mode of checking fields. Skips spatial interlacing check. 
   * YADIF: (Yet Another DeInterlacing Filter) It check pixels of previous, current and next frames to re-create the missed field by some local adaptive method (edge-directed interpolation) and uses spatial check to prevent most artifacts.
   * BWDIF: (Bob Weaver Deinterlacing Filter): motion adaptive deinterlacing based on yadif with the use of w3fdif and cubic interpolation algorithms.

   .. rst-class:: clear-both

   :guilabel:`Render full color range` - Check this box if you need 10-bit color instead of 8-bit color. Please note that this does not work with effects (yet).

   :guilabel:`Render at Preview Resolution` - Check this box if you want to use the same resolution as set in the Project Monitor. Useful for quick renderings to check or verify things.

   .. ..versionadded: 24.02

   :guilabel:`Use Proxy Clips` - Check this box if you want the use the proxy clips for rendering. Useful for quick renderings to check or verify things.

   :guilabel:`Rescale` - Select this if you want the rendered video to have a different resolution than what is set in the Project Settings. Useful for quick renderings to check or verify things.

   .. figure:: /images/exporting/kdenlive2304_rendering-video_overlay.webp
      :align: right

      Render overlay

   :guilabel:`Render Overlay` - This option overlays a time code or frame count over the rendered video. The overlay will be over the *entire* rendered project. Alternatively you can use the :doc:`/effects_and_filters/video_effects/generate/dynamic_text` effect to overlay selected regions of the video.

   .. rst-class:: clear-both

   .. ..versionadded:: 24.05

   .. figure:: /images/exporting/kdenlive2405_rendering-video_aspect-ratio.webp
      :align: right

      Aspect Ratio

   :guilabel:`Aspect Ratio` - With this option you can choose your desired aspect ratio for the rendered video. It passes the selection to the rendering profile by cropping the video in the timeline to the desired aspect ratio.

   .. rst-class:: clear-both
   +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++   

.. _rendering-more_options-audio:

Audio
~~~~~

.. .. versionchanged:: 22.04
   The audio checkbox is simply a checkbox - no automatic audio export anymore

By default, Kdenlive will produce an audio stream. You can turn this off in case you only need a video stream.

.. figure:: /images/exporting/kdenlive2304_rendering-audio.webp
   :width: 250px
   :figwidth: 250px
   :align: left

   Rendering options for audio

You can also instruct Kdenlive to produce separate files for each audio track. Note that in that case the produced video will not have an audio stream at all, and you would need to mux it separately if you need a video with only one audio stream and the others as separate files.

.. rst-class:: clear-both


.. _rendering-more_options-custom_quality:

Custom Quality
~~~~~~~~~~~~~~

.. figure:: /images/exporting/kdenlive2304_rendering-custom_quality.webp
   :width: 250px
   :figwidth: 250px
   :align: left

   Rendering options for custom quality

Turn this on and then use the slider to manually adjust the quality settings for the rendering process. Note that this has an influence on file size and rendering time. Only recommended for the final *final* render.

.. rst-class:: clear-both


.. _rendering-more_options-encoder:

Encoder
~~~~~~~

.. figure:: /images/exporting/kdenlive2304_rendering-encoder.webp
   :width: 250px
   :figwidth: 250px
   :align: left

   Rendering options for encoder usage

Use the slider to change the speed setting from 'very slow' to 'ultra fast'.

If you have a CPU capable of multi-threading you can select the number of *Encoding threads* to be passed to melt\ [1]_. For encoding with certain codecs (MPEG-2, MPEG-4, H.264, and VP8) Kdenlive can use more than one thread and thus make use of multiple cores. Increase this number to take advantage of this feature on multi-core machines. It is recommended to use a maximum of half of the available threads for stability reasons.


.. _render-more_options_parallel_processing:

Parallel Processing
~~~~~~~~~~~~~~~~~~~

.. figure:: /images/exporting/kdenlive2304_rendering-parallel_proc.webp
   :width: 250px
   :figwidth: 250px
   :align: left

   Rendering options for parallel processing

Enable parallel processing. If enabled, MLT tries to hand off frame generation to different threads. While this reduces rendering time, it can also introduce artifacts because some effects need to look several frames ahead or back that are being handled by a different thread. It is recommended to use a maximum of half of the available threads for stability reasons.

.. warning:: Parallel Processing is still (version 23.04.1) somewhat experimental and may result in rendering artifacts, crashes during render or other unwanted effects.


.. _render-more_options_other_options:

Other Options
~~~~~~~~~~~~~

.. figure:: /images/exporting/rendering-render_dialog_other-2612.webp

   Other rendering options

:18: Enable 2-pass encoding

:19: Enable export of metadata. See :doc:`/tips_and_tricks/how-tos/adding_meta_data_to_mp4_video`.

   You can check the metadata in the rendered video by entering this in a terminal window:

   .. code-block:: bash

      $ ffprobe <your_video>

:20: If there is at least one subtitle track, this allows you to embed the subtitle track instead of burning the subtitles into the video. Please note that you need to choose a proper container for this to work, for example :file:`MKV`.

:21: This will open the default file manager of your :abbr:`OS (Operating System)` in the location of your rendered file

:22: This will open the default media player associated with the file format of your rendered video and play the video

:23: This will prevent the rendering log files from being deleted after a successful rendering

:24: This will add the rendered video as a new clip to the project bin of the current project

.. ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
   updated this section with inline text (above)

   :guilabel:`2 pass` - Two pass rendering allows better control over the final rendered file size. Compatible with variable bit rate, and only relevant for some video codecs.

   :guilabel:`Export metadata` - Check this box to have the metadata entered in the :doc:`Project Settings</project_and_asset_management/project_settings/tab_meta_data>` placed into the :ref:`metadata of the rendered file<metadata>`.

   :guilabel:`Embed subtitles instead of burning them in` - Creates a stream for subtitles in the container (container needs to support that, for example MKV)

   :guilabel:`Open folder after export` - Opens the folder where the file was saved in the default file manager application

   :guilabel:`Play after render` - Opens the default media player application and plays the rendered file

   :guilabel:`Keep log files` - When enabled, add link to quickly open the .mlt playlist file used for rendering

   :guilabel:`Add to Project Bin` - It automatically adds the resulting file to the Project Bin when successfully rendered. In some workflows, it is useful to render a part of a project and add it to the Project Bin for reuse or for adding effects.

   .. _metadata:

   **Metadata example**

   .. container:: clear-both

      .. figure:: /images/exporting/kdenlive2304_project_settings_metadata.webp
         :align: left
         :width: 400px
         :figwidth: 400px

         Metadata for the project

      In this example, metadata was entered in the Project Settings dialog.

      You can edit this by clicking on the :guilabel:`Edit metadata` link in the rendering dialog (:guilabel:`More options` must be checked). For this example a new field **Kdenlive Version** was added (using :kbd:`+`) and a value of *23.04.1* entered.

   .. rst-class:: clear-both
.. +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++


.. _rendering-guides:

Rendering Using Timeline Markers
================================

:ref:`Timeline Markers <guides>` can help organize your project while you work on it and when you share it with the world. You can use timeline markers to keep track of areas or to generate rendering scripts that will do the mundane task for you. This feature makes exporting sections of your project quite easy.

For more details about markers, how to add and manage them, refer to the :ref:`Timeline marker <guides>` section of the documentation.

Using Marker Zones
------------------

.. container::

   .. figure:: /images/exporting/kdenlive2304_rendering-guide_zones.webp
      :align: left
      :width: 340px
      :figwidth: 340px

      Using marker zones to render a section

   With this option you define the start and end point for the render by selecting specific timeline markers.

.. rst-class:: clear-both

.. container::

   .. figure:: /images/exporting/kdenlive2304_rendering-guide_zones_5a.webp
      :align: left
      :width: 160px

   .. figure:: /images/exporting/kdenlive2304_rendering-guide_zones_5b.webp
      :align: left
      :width: 160px

   Choose which timeline markers will establish the regions of the video you want to export using the pull down menus next to :guilabel:`From` and :guilabel:`to`. In this example *Section 1* to *Section 1 End* will be used to define the section to be rendered.

.. rst-class:: clear-both


.. _rendering-multi_export:

Using Markers for Multi-Export
------------------------------

.. .. versionadded:: 22.04

With this option you use timeline markers to divide the timeline in pieces that will be rendered as individual files on one go. You do not need to define each section or piece individually.

.. figure:: /images/exporting/render_guide_multi-export_example_22-04.png
   :width: 400px
   :figwidth: 400px
   :align: left

   Defined timeline markers to be used for multi-export

The selection of timeline marker categories indicates which timeline markers will be considered for rendering.

.. rst-class:: clear-both

In this example, there are the following options:

*	"All Categories": This leads to four files:

   * `projectname-begin.mp4` (from 00:00:00 to "guide1")
   * `projectname-Marker1.mp4` (from "guide1" to "guide2")
   * `projectname-Marker2.mp4` (from "guide2" to "guide3")
   * `projectname-Marker3.mp4` (from "guide3" to the end)

*	"Category 0 (purple)": This leads to three files:

   * `projectname-begin.mp4` (from 00:00:00 to "guide1")
   * `projectname-Marker1.mp4` (from "guide1" to "guide2")
   * `projectname-Marker2.mp4` (from "guide2" to the end)

*	"Category 1 (blue)": This leads to two files:

   * `projectname-begin.mp4` (from 00:00:00 to "guide3")
   * `projectname-Marker3.mp4` (from "guide3" to the end)

.. note::
   * If timeline markers are behind the last timeline clip, they are ignored.
   * If a timeline marker sits right at the beginning of the timeline, the name of that timeline marker is used instead of "begin".
   * If two timeline markers have the same name, an underscore and a number will be added to the file name.

.. warning:: As of this writing, the appimage of version 23.04.1 is having issues with the scripts generated with this function. Only one of the scripts is executed successfully but the other scripts remain in status 'Waiting...'. Unfortunately, a manual start of the scripts is not possible either.


.. _rendering-batch_mode:

Rendering in Batch Mode
=======================

If you have a lot of rendering jobs to do, you can use **Kdenlive** to create rendering scripts which you can accumulate and then execute in batch mode overnight. **Kdenlive** stores the scripts in the folder specified in :menuselection:`Menu --> Settings --> Configure Kdenlive --> Environment -->` :ref:`Default folders<configure_environment_default_folders>`.

Generating Rendering Scripts
----------------------------

.. figure:: /images/exporting/rendering-scripts_name-2612.webp
   :width: 200px
   :figwidth: 200px
   :align: left

Instead of :guilabel:`Render to File` click on :guilabel:`Generate Script` and enter the name for the script.

.. rst-class:: clear-both

The script is added to the stored playlist in the :guilabel:`Scripts` tab. You can go back to this tab anytime when you are ready to start the script(s).

.. figure:: /images/exporting/rendering-scripts-2612.webp
   :width: 400px
   :align: left

After saving the script, the top tab in the window switches to :guilabel:`Scripts`. This lists all the scripts you have generated, including scripts from other projects.

Select the script(s) you want to start and click on :guilabel:`Start Script`. See the chapter :ref:`rendering_start_script` below.

:guilabel:`Delete Script` deletes the selected script(s).

:guilabel:`Copy Command` copies the rendering command to the clipboard. This is helpful if you maintain shell scripts for batch rendering doing more elaborate things like trigger clean-up actions or notifications. See the chapter :ref:`rendering-command_line` below.


.. ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
   rewrote this section (see above)

   Generating Rendering Scripts
   ----------------------------

.. .. container:: clear-both
   .. figure:: /images/exporting/kdenlive2304_rendering-guide_zones_6.webp
      :align: left
      :width: 345px

   Now you can render this to a file or generate a script that will render this timeline marker zone to a file. Click :guilabel:`Generate Script` and a dialog appears asking you to name the script. **Kdenlive** stores the clips in the folder specified in :menuselection:`Menu --> Settings --> Configure Kdenlive --> Environment -->` :ref:`Default Folders <configure_environment_default_folders>`.

   .. rst-class:: clear-both

   .. figure:: /images/exporting/kdenlive2304_rendering-stored_playlist.webp
      :align: left
      :width: 400px

   After saving the script, the top tab in the window switches to :guilabel:`Scripts`. This lists all the scripts you have generated, including scripts from other projects.

   In this example three scripts were created based on the timeline markers in the timeline. Be sure and keep the :file:`.mlt` extension otherwise the rendering script will not be generated.

   .. rst-class:: clear-both

.. _rendering_start_script:

Starting Your Rendering Scripts
-------------------------------

Scripts can be started individually by selecting the script and clicking the :guilabel:`Start Script` button. Or you select all the scripts you want to batch-process by using :kbd:`Shift` or :kbd:`Ctrl` to select ranges or add individual scripts to the selection, respectively.

.. figure:: /images/exporting/rendering-job_queue_selected-2612.webp
   :align: left
   :width: 400px

:guilabel:`Copy Selected Command` copies the render script command to the clipboard. See the chpater :ref:`rendering-command_line` below.

.. rst-class:: clear-both

After clicking :guilabel:`Start Selected Scripts`, Kdenlive switches to the *Job Queue* tab. Here you will see which script is being run and how many more are waiting to be run. If you have a large queue and you want to run the rendering after hours, you can take advantage of the nifty checkbox in the bottom left: :guilabel:`Shutdown computer after renderings`

Once you have submitted a rendering job and it is up and running in the **Job Queue**, you can drag the render window out of the way or even close it, and continue editing the project, or load a new project and render that one, too. Any subsequent render jobs will go into the **Job Queue**. Editing the project after a render job has been submitted will not change the settings on that job.

.. figure:: /images/exporting/rendering-job_queue_running-2612.webp
   :width: 400px

.. rst-class:: clear-both


.. _rendering-command_line:

Starting Your Rendering Scripts in a Command Line Terminal
----------------------------------------------------------

.. ..version-added:: 26.12 Copy script command

:guilabel:`Copy Command` copied the script rendering command to the clipboard. From there you can paste it directly into a terminal session (Linux) or the CMD prompt (Windows). The format is:

.. code-block:: bash

   "/path/to/kdenlive/executable" --render "/path/to/kdenlive/scripts/<script_name>.mlt"

It also allows you to create shell scripts for more elaborate tasks around the mere rendering job.
   
Another use case is for troubleshooting purposes. There could be times when you want to run the render script from the terminal prompt. Rendering in the terminal produces logging information that can assist in debugging rendering issues.

To render the video in the terminal ...

* Note the location where **Kdenlive** has saved the script
* Open a terminal and change directories to the location of the :file:`.mlt` script
* Run melt with the :file:`.mlt` script

.. code-block:: bash

  $ cd /path/to/kdenlive/scripts

  $ melt your_script.mlt


.. _rendering-sharing_video:

Sharing your Videos
===================

.. .. versionadded:: 22.04.1
   Option to share videos immediately after rendering

.. .. versionchanged:: 23.04.1
   Added upload to YouTube and NextCloud

If you want to share your work right after you finished rendering you can click on :guilabel:`Share` and select one of the options.

.. figure:: /images/exporting/kdenlive2304_rendering-share_video.webp
   :align: left

* **Send via Email** - Opens your default email application with the video file as an attachment in a new email window
* **Send to Device**
* **Send via Bluetooth**
* **YouTube**\ [2]_ - Opens a dialog window to enter your account, tags and a comment. You can upload directly from there.
* **Nextcloud**\ [2]_ - Opens a dialog window to select your account and enter the folder to upload to. You can upload directly from there.
* **Send via Telegram** - Opens the Telegram desktop app

.. rst-class:: clear-both


----

**Notes**

.. |melt| raw:: html

   <a href="https://www.mltframework.org/docs/melt/" target="_blank">Melt</a>

.. |melt_doc| raw:: html

   <a href="https://www.mltframework.org/plugins/ConsumerAvformat/#threads" target="_blank">Melt documentation</a>

.. |melt_faq| raw:: html

   <a href="https://www.mltframework.org/faq/#does-mlt-take-advantage-of-multiple-cores-or-how-do-i-enable-parallel-processing" target="_blank">Melt FAQ</a>

.. [1] Melt is the engine Kdenlive uses for compositing and effects rendering. It is part of the MLT framework. For more details refer to the |melt| documentation. See the |melt_doc| on threads and the |melt_faq| on multi-threading.

.. [2] May not be available in all distros and/or appimages

.. [3] It renders only the 10 bit pipeline if you choose 10 bit :ref:`effects <effects-effects_tab>` or :ref:`compositing <compositions-effects_tab>` avfilter only