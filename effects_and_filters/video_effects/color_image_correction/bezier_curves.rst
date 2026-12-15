.. meta::

   :description: Kdenlive Video Effects - Bezier Curves
   :keywords: KDE, Kdenlive, video editor, help, learn, easy, effects, filter, video effects, color and image correction, bezier curves

   :authors: - Ttguy (https://userbase.kde.org/User:Ttguy)
             - Bernd Jordan (https://discuss.kde.org/u/berndmj)

   :license: Creative Commons License SA 4.0


.. |frei0r_curves| raw:: html

   <a href="https://www.mltframework.org/plugins/FilterFrei0r-curves/" target="_blank">curves</a>

.. |thediveo_grading| raw:: html

   <a href="http://thediveo-e.blogspot.de/2013/10/grading-of-hero-3-above-waterline.html" target="_blank">TheDiveO</a>


Bezier Curves
=============

.. figure:: /images/effects_and_compositions/effects-bezier_curves-2612.webp
   :width: 365px
   :figwidth: 365px
   :align: left

.. sidebar:: |kdenlive-show-video| Bezier Curves

   :**Status**:
      Maintained
   :**Keyframes**:
      No
   :**Source library**:
      frei0r
   :**Source filter**:
      |frei0r_curves|
   :**Available**:
      |linux| |appimage| |windows| |apple|
   :**On Master only**:
      No
   :**Known bugs**:
      No

.. rst-class:: clear-both


.. rubric:: Description

This effect is used to adjust the color levels similar to the :doc:`/effects_and_filters/video_effects/color_image_correction/3_point_balance` but with finer control. Although the effect defaults to the RGB channel, it is mostly used with the :term:`Luma` channel.

.. seealso::
   See also the :doc:`/effects_and_filters/video_effects/color_image_correction/curves_frei0r` and :doc:`/effects_and_filters/video_effects/color_image_correction/curves_avfilter` effects.

Click anywhere on the graph paper to insert a node. Use the extended handles on the node to adjust the steepness of the curve leading to and leaving the point.

.. ..versionadded: 26.12 Open curve editor as separate resizable window

You can open the curve editor in a separate resizable window by clicking on the |window-new| icon.


.. rubric:: Parameters

.. list-table::
   :header-rows: 1
   :width: 100%
   :widths: 20 10 70
   :class: table-wrap

   * - Parameter
     - Value
     - Description
   * - Channel
     - Selection
     - Sets the channel to operate on
   * - Luma formula
     - Selection
     - Defines the :term:`color space` to operate in

The following selection items are available:

:guilabel:`Channel`

.. list-table::
   :width: 100%
   :widths: 20 80
   :class: table-simple

   * - RGB
     - Default (all color channels)
   * - Red
     - 
   * - Green
     - 
   * - Blue
     - 
   * - Alpha
     - 
   * - :term:`Luma`
     - 
   * - :term:`Hue`
     - 
   * - Saturation
     - 

:guilabel:`Luma formula`

.. list-table::
   :width: 100%
   :widths: 20 80
   :class: table-simple

   * - Rec. 601
     - 
   * - Rec. 709
     - (default)

.. rst-class:: clear-both


.. rubric:: Notes
   
See |thediveo_grading| blog for an example of how to use this effect to color grade clips.
