.. meta::
   :description: Kdenlive Documentation - File Management - Auto Saves
   :keywords: KDE, Kdenlive, project bin, working, file, management, auto save, documentation, user manual, video editor, open source, free, learn, easy

.. metadata-placeholder

   :authors: - Julius Künzel <jk.kdedev@smartlab.uber.space 
             - Eugen Mohr
             - Bernd Jordan (https://discuss.kde.org/u/berndmj)

   :license: Creative Commons License SA 4.0



Auto Save
=========

.. .. versionchanged::25.08


.. figure:: /images/project_and_asset_management/file-management_auto-save_2508.webp
   :width: 100px
   :figwidth: 500px
   
   Green square top right: Auto save is ongoing

Auto-save files are generated according to the settings in :menuselection:`Menu --> Settings --> Configure Kdenlive --> Misc` see :doc:`Misc </getting_started/configure_kdenlive/configuration_misc>` (default is every 60 seconds and/or 25 operations). This is where you can switch it on or off. 

Creating a backup file is offered the first time after you open the project again in case the auto save is newer than the version of the last saved project file.

Auto-save files are stored in the stalefiles folder:

| |linux|: :file:`~/.cache/stalefiles/kdenlive/`
| |windows|: :file:`%LocalAppData%\\stalefiles\\kdenlive\\`
| |apple|: :file:`~/Library/Caches/stalefiles/kdenlive/`


.. |fosslinux| raw:: html

   <a href="https://www.fosslinux.com/163873/recover-unsaved-kdenlive-project.htm" target="_blank">FOSS|Linux</a>

.. |link-ext| image:: /images/icons/globe.svg
      :width: 14px

.. seealso:: There is a great article about the differences between recovery and backups on |fosslinux|\ |link-ext|.
