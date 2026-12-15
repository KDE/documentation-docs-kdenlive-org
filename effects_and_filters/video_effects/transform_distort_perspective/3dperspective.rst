.. meta::

   :description: Kdenlive Video Effects - 3D Perspective
   :keywords: KDE, Kdenlive, video editor, help, learn, easy, effects, filter, video effects, transform, distort, perspective, 3D

.. metadata-placeholder

   :authors: - Bernd Jordan (https://discuss.kde.org/u/berndmj)

   :license: Creative Commons License SA 4.0


3D Perspective
==============

.. figure:: /images/effects_and_compositions/effects-3dperspective-2612.webp
   :width: 365px
   :figwidth: 365px
   :align: left
   
.. sidebar:: |kdenlive-show-video| 3D Perspective

   :**Status**:
      Maintained
   :**Keyframes**:
      Yes
   :**Source library**:
      frei0r
   :**Source filter**:
      3dperspective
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

This effect/filter simulates a 3D plane rotation with adjustable perspective strength, like a fake-3D camera transform. See the :ref:`Notes <3dperspective_notes>` below for an explanation how this effect works and the parameters need to be interpreted.

.. rubric:: Parameters

.. list-table::
   :header-rows: 1
   :width: 100%
   :widths: 30 10 60
   :class: table-wrap

   * - Parameter
     - Value
     - Description
   * - Yaw
     - Slider
     - Amount of rotation about Z-axis (pointing up)
   * - Pitch
     - Slider
     - Amount of rotation about Y-axis (pointing right)
   * - Roll
     - Slider
     - Amount of rotation about X-axis (pointing into the screen)
   * - Perspective
     - Slider
     - Amount of persepctive distortion (default is 70%)
   * - Zoom
     - Slider
     - Amount of zoom (maximum of 400%)
   * - Pan horizontal
     - Slider
     - Horizontal displacement
   * - Pan vertical
     - Slider
     - Vertical displacement


.. _3dperspective_notes:

.. rubric:: Notes
   
3D Perspective may move corners of the image outside of the viewport (or canvas). You can use the Pan parameters to move the image around within the viewport if needed.

.. note::
  The :doc:`Transform</effects_and_filters/video_effects/transform_distort_perspective/transform>` effect does not move the image back into the viewport. You need to use the :guilabel:`Pan horizontal/vertical` parameters.

Yaw, Pitch, and Roll are terms mostly used in aviation describing the movement of an aircraft in 3D space. Technically, there are six degrees of movement for a rigid body going through a medium but for illustration purposes we are using just three.

:Pitch: Nose up or tail up
  
  .. figure:: /images/effects_and_compositions/effects-3dperspective_aileron_pitch.gif
     :width: 100px
     :figwidth: 300px

     (image courtesy Wikipedia\ [1]_)

:Yaw: Nose moves from side to side
  
  .. figure:: /images/effects_and_compositions/effects-3dperspective_aileron_yaw.gif
     :width: 100px
     :figwidth: 300px   

     (image courtesy Wikipedia\ [1]_)

:Roll: A circular (clockwise or anticlockwise) movement of the body as it moves forward
  
  .. figure:: /images/effects_and_compositions/effects-3dperspective_aileron_roll.gif
     :width: 100px
     :figwidth: 300px   

     (image courtesy Wikipedia\ [1]_)


----

.. |pyr| raw:: html

   <a href="https://simple.wikipedia.org/wiki/Pitch,_yaw,_and_roll" target="_blank">Pitch, Yaw, and Roll</a>

.. |axes| raw:: html

   <a href="https://en.wikipedia.org/wiki/Aircraft_principal_axes#Principal_axes" target="_blank">Principal axes</a>

.. [1] For more details refer to the Wikipedia article about |pyr|. Images were taken from the article about |axes|.
