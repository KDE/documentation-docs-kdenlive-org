.. meta::

   :description: Kdenlive Video Effects - Whirl and Pinch
   :keywords: KDE, Kdenlive, video editor, help, learn, easy, effects, filter, video effects, distort, whirl, pinch, whirlpinch0r

.. metadata-placeholder

   :authors: - Bernd Jordan (https://discuss.kde.org/u/berndmj)

   :license: Creative Commons License SA 4.0


Whirl and Pinch
===============

.. figure:: /images/effects_and_compositions/effects-whirlpinch0r-2612.webp
   :width: 365px
   :figwidth: 365px
   :align: left
   
.. sidebar:: |kdenlive-show-video| Whirlpinch0r

   :**Status**:
      Maintained
   :**Keyframes**:
      Yes
   :**Source library**:
      MLT
   :**Source filter**:
      whirlpinch0r
   :**Available**:
      |linux| |appimage| |windows| |apple|
   :**On Master only**:
      No
   :**Known bugs**:
      No
   :**Color depth**:
      8bit
   :**Tutorial**:
      No

.. rst-class:: clear-both


.. rubric:: Description

This effect/filter creates a whirl or pinch effect.


.. rubric:: Parameters

.. list-table::
   :header-rows: 1
   :width: 100%
   :widths: 20 10 70
   :class: table-wrap

   * - Parameter
     - Value
     - Description
   * - Whirl
     - Slider
     - Amount of whirl. 0 means -720 degrees, 0.5 is neutral (no whirl), 1 means +720 degrees.
   * - Pinch
     - Slider
     - Amount of pinching. 0 means pinch out, 0.5 is neutral (no pinch), 1 means pinch in.
   * - Radius
     - Float
     - Radius. 1 means the entire frame is affected.
   * - Center X
     - Slider
     - Horizontal position
   * - Center Y
     - Slider
     - Vertical position


.. rubric:: Examples

.. figure:: /images/effects_and_compositions/effects-whirlpinch0r_example_1-2612.webp
   :width: 365px
   :figwidth: 365px
   :align: left

   Whirl

.. figure:: /images/effects_and_compositions/effects-whirlpinch0r_example_2-2612.webp
   :width: 365px
   :figwidth: 365px
   :align: left

   Pinch in (:doc:`/effects_and_filters/video_effects/generate/drawgrid` used for illustration)
