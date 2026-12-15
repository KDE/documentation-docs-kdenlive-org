.. meta::

   :description: Kdenlive Video Effects - Motion Extraction
   :keywords: KDE, Kdenlive, video editor, help, learn, easy, effects, filter, video effects, motion, extraction, motiondiff0r

.. metadata-placeholders

   :authors: - Bernd Jordan (https://discuss.kde.org/u/berndmj)

   :license: Creative Commons License SA 4.0


Motion Extraction
=================

.. figure:: /images/effects_and_compositions/effects-motiondiff0r-2612.webp
   :width: 365px
   :figwidth: 365px
   :align: left
   
.. sidebar:: |kdenlive-show-video| Motion Extraction

   :**Status**:
      Maintained
   :**Keyframes**:
      Yes
   :**Source library**:
      frei0r
   :**Source filter**:
      motiondiff0r
   :**Available**:
      |linux| |appimage| |windows| |apple|
   :**On Master only**:
      No
   :**Known bugs**:
      No

.. rst-class:: clear-both


.. rubric:: Description

This effect/filter reveals motion by comparing the current frame with a delayed copy of the stream.


.. rubric:: Parameters

.. list-table::
   :header-rows: 1
   :width: 100%
   :widths: 20 10 70
   :class: table-wrap

   * - Parameter
     - Value
     - Description
   * - Mode
     - Selection
     - Sets the delay in number of frames (capped at 16)
   * - Monochrome
     - Switch
     - Compare luminance only and produce a grayscale result
   * - Time Offset
     - Slider
     - Time offset in seconds (0-2). Limited to 128 frames / 1 GiB of history; 0 = previous frame
   * - Blend
     - Percentage
     - Opacity of the inverted delayed frame in negative overlay mode
   * - Contrast
     - Float
     - Amplification of the differences
   * - Threshold
     - Float
     - Ignore differences smaller than this to suppress noise
