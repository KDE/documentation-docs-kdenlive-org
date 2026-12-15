.. meta::

   :description: Kdenlive Video Effects - HQ 3D Denoiser (avfilter)
   :keywords: KDE, Kdenlive, video editor, help, learn, easy, effects, filter, video effects, grain and noise, miscellaneous, high quality, denoiser, avfilter

.. metadata-placeholder

   :authors: - Bernd Jordan (https://discuss.kde.org/u/berndmj)

   :license: Creative Commons License SA 4.0


HQ 3D Denoiser (avfilter)
=========================

.. figure:: /images/effects_and_compositions/effects-hqdn3d_avfilter-2612.webp
   :width: 365px
   :figwidth: 365px
   :align: left
   
.. sidebar:: |kdenlive-show-video| HQ 3D Denoiser (avfilter)

   :**Status**:
      Maintained
   :**Keyframes**:
      Yes
   :**Source library**:
      avfilter
   :**Source filter**:
      hqdn3d
   :**Available**:
      |appimage| |windows| |apple|
   :**On Master only**:
      No
   :**Known bugs**:
      No
   :**Color depth**:
      8bit
   :**Tutorial**:
      :ref:`Yes <tutorials-hqdn3d>` |view-presentation|

.. rst-class:: clear-both


.. rubric:: Description

This is a high precision/quality 3D denoise filter. It aims to reduce image noise, producing smooth images and making still images really still. It should enhance compressibility.


.. rubric:: Parameters

.. list-table::
   :header-rows: 1
   :width: 100%
   :widths: 20 10 70
   :class: table-wrap

   * - Parameter
     - Value
     - Description
   * - Spatial Luma Strength
     - Integer
     - Specifies spatial luma strength
   * - Spatial Chroma Strength
     - Integer
     - Specifies spatial chroma strength
   * - Temporal Luma Strength
     - Integer
     - Specifies luma temporal strength
   * - Temporal Chroma Strength
     - Integer
     - Specifies chroma temporal strength
