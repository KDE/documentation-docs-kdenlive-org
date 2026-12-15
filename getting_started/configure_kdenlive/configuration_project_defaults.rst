.. meta::
   :description: Kdenlive Documentation - Configuration Project Defaults
   :keywords: KDE, Kdenlive, documentation, user manual, configuration, settings, preferences, project, defaults, proxy, markers, tags, video editor, open source, free, learn, easy


.. metadata-placeholder

   :authors: - Bernd Jordan (https://discuss.kde.org/u/berndmj)

   :license: Creative Commons License SA 4.0


Project Defaults
----------------

Kdenlive uses these settings for creating a new project (see Menu > File > New, or when Kdenlive starts and the option for opening the last project is not checked). To change the parameters for a currently open project, use the :doc:`Project Settings </project_and_asset_management/project_settings>`. Please note that while changing parameter for the open project is possible, it is not recommended as it may break things like keyframes and cuts.

.. ..versionadded: 26.12 Project Defaults with three tabs for Settings, Proxy, and Markers and Tags

The Project Defaults section has three tabs:

:`Settings`_: Here are the settings for project folders, profile, and tracks.

:`Proxy`_: This section is for settings pertaining to the creation of proxy files.

:`Markers and Tags`_: Here you define the marker categories, tags, and their respective color codes.

.. _project_defaults_settings:

Settings
~~~~~~~~

.. figure:: /images/getting_started/configure-project_defaults_settings-2612.webp
   :width: 100%
   :figwidth: 100%
   
   The Project Defaults section

:1: :guilabel:`Project Folder`. This is an important setting for keeping your projects organized and your file system shipshape. Kdenlive creates the following folders for each project: :file:`audiothumbs`, :file:`sequences`, :file:`videothumbs`, and :file:`workfiles`. See also :doc:`/getting_started/configure_kdenlive/configuration_info`.

:1a: If set to :guilabel:`Default`, Kdenlive will create these folders in a special folder in the installation path. For Linux this is :file:`/home/<username>/.var/app/org.kde.kdenlive/cache/kdenlive/<projectID>/`. For Windows this is :file:`%APPDATA\\Local\\kdenlive\\cache`.

:1b: :guilabel:`Parent folder of project file`. If this is selected, Kdenlive will create the folders for the project in the parent folder of the project file. For example, if your project file is in :file:`/home/my/projects/project_1/`, Kdenlive will create project related files in :file:`../project_1/`: :file:`/home/my/projects/project_1/audiothumbs/`, :file:`/home/my/projects/project_1/sequences/`, etc.

:1c: :guilabel:`Custom project folder`: You can specify a folder to use for these project folders.

:2: :guilabel:`Select the Default Profile (preset)`. In this section you define which of the profiles to be used when creating a new project. Use the filters for :guilabel:`Fps` and :guilabel:`Scanning` (the old fashioned reference to :term:`interlaced` or :term:`progressive`). You can create a new profile from here by clicking on |configure|\ :guilabel:`Manage project profiles` icon. For details about how to do that, please see :ref:`Project Profiles / Preset <project_profile>`.

:3: :guilabel:`Video/Audio Tracks`. Determines the number of video and tracks a new project has. You can add and delete tracks later at any time.

:4: :guilabel:`Audio channels`. Determines how many channels each audio track supports. Options are **2 channels (stereo)** (default), **4 channels**, and **6 channels**.

:5: :guilabel:`Timeline Preview profile`. Select which encoding profile to use for the :doc:`Preview Render </tips_and_tricks/tips_and_tricks/timeline_preview_rendering>` function. The available options depend on your HW and installed codecs. You can manage the profiles by clicking on the |configure|\ :guilabel:`Show profile parameters` icon. To see the profile parameters in the text window below the profile selection field, click on the |help-about| icon.


.. rubric:: Encoding Profiles
   
.. figure:: /images/getting_started/configure_project_defaults_preview_profiles_2412.webp
   :width: 500px
   :figwidth: 500px
   
   Timeline Preview profiles

:1: List of available profiles

:2: The parameters used in the selected profile

:3: Click on |list-add| to create a new profile based on the selected one, |document-edit| to edit the selected profile, |edit-delete| to delete the selected profile. |edit-download| does not have a function yet.


.. _project_defaults_proxy:

Proxy
~~~~~

.. figure:: /images/getting_started/configure-project_defaults_proxy-2612.webp
   :width: 700px
   :figwidth: 700px
   
   The Project Defaults section Proxy tab

:1: :guilabel:`Enable proxy clips`. In order to be able to use proxy clips at all, they have to be enabled.

:2: :guilabel:`Generate for videos larger than`. If checked, proxy clips will be automatically generated for video files larger than the selected amount of pixels wide upon adding them to the project bin.

:3: :guilabel:`Proxy video resize (width)`. Specify the target width of the proxy clips in pixels.

:4: :guilabel:`Encoding profile`. Select the profile you want Kdenlive to use for creating the proxy clips. The available options depend on your HW. Choose one that offers a good compromise of speed and compression. Click on |configure| to manage the available profiles.

:5: :guilabel:`Profile for clips with alpha channel`. Select the profile you want Kdenlive to use for creating the proxy clips with an alpha channel. The available options depend on your HW. Choose one that offers a good compromise of speed and compression. Click on |configure| to manage the available profiles.

:6: :guilabel:`Generate for images larger than`. If checked, proxy clips will be automatically generated for image files larger than the selected amount of pixels wide upon adding them to the project bin.

:7: :guilabel:`Proxy image resize (width)`. Specify the target width of the proxy clips in pixels.

:8: :guilabel:`External proxy clips`. If enabled, Kdenlive will use proxy files of the specified type that are generated by certain cameras already. Examples are GoPro and Sony cameras, and DJI drones. Click on |configure| to manage the available profiles.

:9: :guilabel:`Allowed FFmpeg parameters for proxy clips`. It shows a list of all parameters which FFmpeg allows. If a profile with an unexpected parameter is created or imported, Kdenlive shows a warning and asks the user if they really want to allow these parameters.


.. rubric:: Encoding Profiles

.. figure:: /images/getting_started/configure_proxy_clips_encoding_profiles_2412.webp
   :width: 500px
   :figwidth: 500px
   
   Proxy Clips encoding profiles

:1: List of available profiles

:2: The parameters used in the selected profile

:3: Click on |list-add| to create a new profile based on the selected one, |document-edit| to edit the selected profile, |edit-delete| to delete the selected profile. |edit-download| does not have a function yet.


.. _project_defaults_markers+tags:

Markers and Tags
~~~~~~~~~~~~~~~~

.. figure:: /images/getting_started/configure-project_defaults_markers_tags-2612.webp
   :width: 700px
   :figwidth: 700px
   
   The Project Defaults section Markers and Tags tab

Click on :guilabel:`Add category` to create a new marker category.

Select a category and click on :guilabel:`Edit category` to change the colors and the text, or click on :guilabel:`Delete category` to immediately delete it.

Click on :guilabel:`Add Tag` to create a new project bin tag.

Select a tag and click on :guilabel:`Edit Tag` to change the colors and the text, or click on :guilabel:`Delete Tag` to immediately delete it.


.. warning:: The selected category or tag will be deleted without any further confirmation and will be effective immediately without the need to click on :guilabel:`Apply`. Even clicking :guilabel:`Cancel` or :guilabel:`Restore Defaults` will not bring it back!
