.. meta::
   :description: Kdenlive Documentation - File Management - Collaboration Work
   :keywords: KDE, Kdenlive, project bin, working, file, management, collaboration, work, lock, documentation, user manual, video editor, open source, free, learn, easy

.. metadata-placeholder

   :authors: - Bernd Jordan (https://discuss.kde.org/u/berndmj)

   :license: Creative Commons License SA 4.0


.. ..versionadded:: 26.12


Collaboration Work
==================

When working on a project collaboratively data loss may occur (last save wins). When you want to open a project that is already open in another session, the following warning message is issued: 

.. figure:: /images/project_and_asset_management/open-project-lock_message-2612.webp
   :width: 500px

   Project already opened warning message

You can cancel or open it anyway.

.. note:: Stale locks from a crash on the same machine are detected automatically; headless render (e.g. delayed rendering, render from script) and read-only folders are not blocked.