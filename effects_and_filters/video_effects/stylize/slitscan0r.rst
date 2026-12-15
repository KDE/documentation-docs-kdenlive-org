.. meta::

   :description: Kdenlive Video Effects - SliScan0r
   :keywords: KDE, Kdenlive, video editor, help, learn, easy, effects, filter, video effects, stylize, heatmap0r, slit scan, odyssee 2001

.. metadata-placeholder

   :authors: - Bernd Jordan (https://discuss.kde.org/u/berndmj)

   :license: Creative Commons License SA 4.0

.. ..versionadded:: 26.12

  
Slitscan0r
==========

.. figure:: /images/effects_and_compositions/effects-slitscan0r-2612.webp
   :width: 365px
   :figwidth: 365px
   :align: left
   
.. sidebar:: |kdenlive-show-video| Slitscan0r

   :**Status**:
      Maintained
   :**Keyframes**:
      Yes
   :**Source library**:
      frei0r
   :**Source filter**:
      slitscan0r
   :**Available**:
      |appimage| |windows| |apple|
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

Slit Scan filter with Scan and Stargate modes. Every frame contributes only the pixels under a thin slit, and the slits of consecutive frames are laid side by side, so one axis of the image becomes time.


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
     - Select the mode for this effect. See available options below/
   * - Vertical 
     - Switch
     - Sample a column instead of a row
   * - Reverse
     - Switch
     - Scan: new slits enter at the left/top edge; Stargate: slits flow inwards
   * - Position
     - Slider
     - Position of the slit across the input. 0=left/top, 1=right/bottom
   * - Width
     - Slider
     - Slit width, 1-64 px: how far the image advances per frame
   * - Depth
     - Slider
     - Scan: no function; Stargate: how far the tunnel reaches (size of the dark hole in the middle)
   * - Fade
     - Slider
     - Scan: no function; Stargate: darken the walls with distance, as in a long exposure.

The following selection items are available:

:guilabel:`Mode`

.. list-table::
   :header-rows: 1
   :width: 100%
   :widths: 20 80
   :class: table-wrap

   * - Value
     - Description
   * - Scan
     - Default. The classic slit scan / photo-finish image. The newest slit enters at one edge and older slits scroll towards the other.
   * - Stargate
     - The slit history is projected onto two walls (left/right for a vertical slit, floor/ceiling for a horizontal one) receding to a vanishing point. New slits appear in the distance and flow outwards. This mode is inspired by Douglas Trumbull's slit-scan photography for the Star Gate sequence of *2001: A Space Odyssey*.


.. rubric:: Examples

.. figure:: /images/effects_and_compositions/effects-slitscan0r_example_1-2612.webp
   :width: 365px
   :figwidth: 365px
   :align: left

   Scan horizontal

.. figure:: /images/effects_and_compositions/effects-slitscan0r_example_2-2612.webp
   :width: 365px
   :figwidth: 365px
   :align: left

   Scan vertical

.. figure:: /images/effects_and_compositions/effects-slitscan0r_example_3-2612.webp
   :width: 365px
   :figwidth: 365px
   :align: left

   Stargate horizontal

.. figure:: /images/effects_and_compositions/effects-slitscan0r_example_4-2612.webp
   :width: 365px
   :figwidth: 365px
   :align: left

   Stargate vertical
