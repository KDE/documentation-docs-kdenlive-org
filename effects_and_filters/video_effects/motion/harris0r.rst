.. meta::

   :description: Kdenlive Video Effects - Harris Shutter Effect
   :keywords: KDE, Kdenlive, video editor, help, learn, easy, effects, filter, video effects, motion, harris, shutter, harris0r

.. metadata-placeholders

   :authors: - Bernd Jordan (https://discuss.kde.org/u/berndmj)

   :license: Creative Commons License SA 4.0


Harris Shutter Effect
=====================

.. figure:: /images/effects_and_compositions/effects-harris0r-2612.webp
   :width: 365px
   :figwidth: 365px
   :align: left
   
.. sidebar:: |kdenlive-show-video| Harris Shutter Effect

   :**Status**:
      Maintained
   :**Keyframes**:
      Yes
   :**Source library**:
      frei0r
   :**Source filter**:
      harris0r
   :**Available**:
      |linux| |appimage| |windows| |apple|
   :**On Master only**:
      No
   :**Known bugs**:
      No

.. rst-class:: clear-both


.. rubric:: Description

This effect/filter creates the Haris Shutter Effect: dynamic RGB split with a delay.


.. rubric:: Parameters

.. list-table::
   :header-rows: 1
   :width: 100%
   :widths: 20 10 70
   :class: table-wrap

   * - Parameter
     - Value
     - Description
   * - Simple
     - Switch
     - Use simple effect instead of smooth. Reduces RAM usage, less eye-pleasing.
   * - Delay
     - Slider
     - Sets the delay in number of frames (capped at 16)
