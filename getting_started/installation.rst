.. meta::
   :description: Kdenlive Documentation - How to install Kdenlive
   :keywords: KDE, Kdenlive, install, Installation, documentation, user manual, video editor, open source, free, learn, easy


.. metadata-placeholder

   :authors: - Annew (https://userbase.kde.org/User:Annew)
             - Claus Christensen
             - Yuri Chornoivan
             - Simon Eugster <simon.eu@gmail.com>
             - Jean-Baptiste Mardelle <jb@kdenlive.org>
             - Ttguy (https://userbase.kde.org/User:Ttguy)
             - Vincent Pinon <vpinon@kde.org>
             - Sunab (https://userbase.kde.org/User:Sunab)
             - Jack (https://userbase.kde.org/User:Jack)
             - Roger (https://userbase.kde.org/User:Roger)
             - Xyquadrat (https://userbase.kde.org/User:Xyquadrat)
             - TheMickyRosen-Left (https://userbase.kde.org/User:TheMickyRosen-Left)
             - Carl Schwan <carl@carlschwan.eu>
             - Geolgar (https://userbase.kde.org/User:Geolgar)
             - Tenzen (https://userbase.kde.org/User:Tenzen)
             - Eugen Mohr
             - Bernd Jordan (https://discuss.kde.org/u/berndmj)
             

   :license: Creative Commons License SA 4.0



.. |news_page| raw:: html

   <a href="https://kdenlive.org/en/blog/" target="_blank">news page</a>

.. |download_page| raw:: html

   <a href="https://kdenlive.org/download/" target="_blank">download page</a>

.. |attic| raw:: html

   <a href="https://download.kde.org/Attic/kdenlive/" target="_blank">attic</a>
   


.. _installation:

Installation
============

Kdenlive is released about every three month. See the Kdenlive |news_page| to get the latest information and release notes. And check out :doc:`/more_information/whats_new` for the most recent feature additions.

You can install Kdenlive in two different ways:

- Using an installer
- As a self-contained executable (Windows: *standalone*; Linux: *appimage*).

On macOS you can only use the installer version.

Visit the |download_page| of the Kdenlive web site to get the latest release for your operating system.

You will find all previous Kdenlive versions in the |attic|.

.. .. versionchanged:: 24.08.2

Minimum System Requirements
---------------------------

**Operating system:** 

- 64-bit Windows 10 (1809 or later)\ [2]_ or newer

- Apple macOS 13 (Ventura)\ [1]_ or newer and on Silicon M-Series

- 64-bit Linux

Please see the details below

**CPU:** x86 Intel or AMD; at least one 2 GHz core for SD video, 4 cores for HD video, and 8 cores for 4K video. Please see the details below.

**GPU:** OpenGL 2.0 that works correctly and is compatible. On Windows, you can also use a card with good, compatible DirectX 9 or 11 drivers.

**RAM:** At least 4 GB for SD video, 8 GB for HD video, and 16 GB for 4K video.

.. tip:: If your computer is at the lower end of CPU and RAM requirements, you should use the :ref:`Preview Resolution <ui-monitors_preview_resolution>`, :ref:`Proxy <project_defaults_proxy>` and :doc:`/tips_and_tricks/tips_and_tricks/timeline_preview_rendering` features to help reduce preview lag.
   
.. note:: Video editing is in general relying heavily on CPU power. While Kdenlive has render profiles with GPU support, timeline playback uses the CPU. Therefore, the more powerful your CPU the better the playback performance of Kdenlive. More and better GPU support is on the near-term roadmap.
   

Kdenlive on Linux
-----------------

Kdenlive can be installed on non-KDE Desktops without any issues.

**Packages:** AppImage or Flatpak are the official packages Kdenlive maintains.

.. note:: As of Kdenlive release 24.02, PPA is no longer supported. Only AppImage and Flatpak releases are officially supported.

If you use the Flatpak version, it installs properly in your desktop environment. No further action required.

If you want to use the AppImage, download the AppImage and move it to a directory of your choice and make it executable. Normally you can do this using the file manager of your desktop environment (like Dolphin in KDE Plasma). Right-click the AppImage and select *Properties* and then *Make executable*. Alternatively, you can use the Linux shell command :code:`chmod 777 <appimage_name>` in a terminal. Now you can simply double-click the AppImage file to start Kdenlive or type the AppImage name in a terminal.



Kdenlive on Windows
-------------------

Kdenlive runs only on 64bit version of Windows. Kdenlive runs on Windows 10 (1809 or later) and newer. We cannot guarantee that Kdenlive runs on server or embedded Windows version.

Last version for Windows 7 (Kdenlive 23.08.5) can be `downloaded from the attic <https://download.kde.org/Attic/kdenlive/23.08/windows/>`__.

Kdenlive is available as an install and as a standalone version.

- Install version: Needs administrator rights and gets installed on your local machine. It is also listed as a program.
   
   - It is available for all users on your computer.

   - The Kdenlive files are always located in the same folder.  

- Standalone version: **Does not** need administrator rights and isn't installed. It is **not** listed as a program. Is only accessible for the user who has downloaded the file.  
   
   - If you work with a normal user on your computer, you can use Kdenlive.

   - You can copy the Kdenlive folder on any external drive and run it on a different computer without installing it. However, your personal settings and downloads within Kdenlive are stored on the computer you work on.   

.. epigraph::

   Double click the downloaded file.

   .. figure:: /images/getting_started/kdenlive_zip_self_extracting_archive.webp
      :width: 40%
	  
      Kdenlive self-extracting archive


   Point to the folder you like to store the Kdenlive folder  

   .. figure:: /images/getting_started/kdenlive_bin_folder.webp
      :width: 30%
	  
      Kdenlive bin folder


   To start Kdenlive navigate to the :file:`bin` folder and double-click :file:`kdenlive.exe`. You can also create a shortcut to your Desktop for easy access. Right-click on :file:`kdenlive.exe` and select :guilabel:`Send to ...` and then :guilabel:`Desktop (create shortcut)`.

.. rst-class:: clear-both


Kdenlive in a Windows Domain
----------------------------

If you want to use Kdenlive with domain users using Windows Active Directory and/or Group Policies (GPOs), make sure all users have read/write access to the following folders:

.. epigraph::

   %AppData%\\kdenlive

   %LocalAppData%\\kdenlive   

   %LocalAppData%\\kdenliverc   

   %LocalAppData%\\kdenlive-layoutsrc   

   %LocalAppData%\\kxmlgui5\\kdenlive\kdenliveui.rc   

   %AppData%\\kdenlive\\.backup   

   %LocalAppData%\\knewstuff3

Also make sure no GPO is blocking the access to these folders.


.. _kdenlive_macos:

Kdenlive on macOS
-----------------

.. ..versionchanged: 26.12 macOS 14.4 or newer

Kdenlive runs with Intel-based Macs on macOS 14.4 (Sonoma)\ [1]_ or newer (available on the |download_page|).

.. .. versionadded:: 22.04.0
.. Kdenlive is running with Intel based Macs not older than macOS 10.15 (Catalina)\ [1]_ and on M1.

Last version for macOS 10.13 (High Sierra) is 23.08.5 and can be `downloaded from the attic <https://download.kde.org/Attic/kdenlive/23.08/macOS/>`__.

Last version for macOS 11 (Big Sur) is 24.08.1 and can be `downloaded from the attic <https://download.kde.org/Attic/kdenlive/24.08/macOS/>`__.

Last version for macOS 12 (Monterey) is 25.04.0 and can be `downloaded from the attic <https://download.kde.org/Attic/kdenlive/25.04/macOS/>`__.

Last version for macOS 13 (Ventura) is 26.08.3 and can be `downloaded from the stable release folder <https://cdn.kde.org/ci-builds/multimedia/kdenlive/release-26.08/>`__.


Installation Procedure
~~~~~~~~~~~~~~~~~~~~~~

.. figure:: /images/getting_started/macos_download_option.webp
   :width: 30%
   
   MacOS download option

Choose the option *Open with DiskImageMounter (Default)*.

.. figure:: /images/getting_started/macos_diskimagemounter.webp
   :width: 30%
   
   MacOS DiskImageMounter

When the dmg file is downloaded, the *DiskImageMounter* will open. Drag the *Kdenlive* Logo into the *Applications* Folder.

.. figure:: /images/getting_started/macos_copy.webp
   :width: 30%
   
   MacOS copy

The files get copied.

.. figure:: /images/getting_started/macos_check.webp
   :width: 30%
   
   MacOS check

MacOS will try to check the files for malware.

.. figure:: /images/getting_started/macos_warning.webp
   :width: 30%
   
   MacOS warning

The message *“kdenlive" cannot be opened, because Apple cannot search for malware in it* will appear. Here you have to click :guilabel:`Show in Finder`.

.. figure:: /images/getting_started/macos_right_click.webp
   :width: 30%
   
   MacOS right-click

The Finder opens. Now right click on *Kdenlive* and choose :guilabel:`Open`.

.. figure:: /images/getting_started/macos_open.webp
   :width: 30%
   
   MacOS open

The message that Apple can't search for malware will appear again. Just click on :guilabel:`Open` and Kdenlive will open up.


.. _automatically_check_for_updates:

Automatically Check for Updates
-------------------------------

.. ..versionadded:: 24.02

Kdenlive automatically checks at startup for updates based on the app version (no network connection needed)

.. figure:: /images/getting_started/kdenlive2402_check-for-update.webp
   :width: 80%
   
You can disable this function in :menuselection:`Menu --> Settings --> Configure Kdenlive -->` :doc:`Environment </getting_started/configure_kdenlive/configuration_environment>` by un-checking :guilabel:`Check for updates`. 



----

.. [1] Due to QT6 compatibility the build system was switched to C++17 in January 2022 so minimum macOS requirement is macOS 10.15 (Catalina).
   
   With update to Qt6 in February 2024 the minimum macOS requirement is macOS 11 (Big Sur).
   
   With update to QT6.09 the minimum requirement is macOS 12 (Monterey).
   
   With update to QT6.10 the minimum requirement is macOS 13 (Ventura).

.. [2] With update to Qt6 in February 2024 the minimum requirement is Windows 10 (1809 or later).
