.. meta::

   :description: Kdenlive Video Effects - Shadert0y
   :keywords: KDE, Kdenlive, video editor, help, learn, easy, effects, filter, video effects, generate, shadert0y, shadertoy, plugin

.. metadata-placeholders

   :authors: - Bernd Jordan (https://discuss.kde.org/u/berndmj)

   :license: Creative Commons License SA 4.0


.. |readme| raw:: html
   
   <a href="https://github.com/YousufPro67/shadert0y#shader-file-format" target="_blank">Readme.md</a>

.. |shadertoy| raw:: html

   <a href="https://www.shadertoy.com/" target="_blank">Shadertoy</a>

.. |shadertoy.com| raw:: html

   <a href="https://www.shadertoy.com/" target="_blank">shadertoy.com</a>

.. |repo| raw:: html
   
   <a href="https://github.com/YousufPro67/shadert0y" target="_blank">repository</a>

.. |ext-link| image:: /images/icons/globe.svg
   :width: 14px


Shadert0y
=========

.. figure:: /images/effects_and_compositions/effects-shadert0y-2612.webp
   :width: 365px
   :figwidth: 365px
   :align: left
   
.. sidebar:: |kdenlive-show-video| Shadert0y

   :**Status**:
      Maintained
   :**Keyframes**:
      Yes
   :**Source library**:
      frei0r
   :**Source filter**:
      shadert0y
   :**Available**:
      |linux| |appimage| |windows| |apple|
   :**On Master only**:
      No
   :**Known bugs**:
      No

.. rst-class:: clear-both


.. rubric:: Description

This effect/filter allows to run |shadertoy| GLSL shaders inside Kdenlive. The shader is rendered offscreen using EGL\ [1]_ + OpenGL\ [2]_ 3.3 core, then written back to the video frame.

The script files are essentially text files (:file:`.glsl` or :file:`frag`) and use the Shadertoy scripting language.

.. code-block:: bash
   
   void mainImage(out vec4 fragColor, in vec2 fragCoord)
      {
         vec2 uv = fragCoord / iResolution.xy;
         fragColor = vec4(uv, 0.5 + 0.5 * sin(iTime), 1.0);
      }

Details about the scripts can be found in the shadertoy |readme|\ |ext-link| file. A full documentation of the Shadertoy scripting language is available on |shadertoy.com|\ |ext-link|.

For more details about the :code:`frei0r.shadert0y` plugin refer to its |repo|\ |ext-link|.

.. rubric:: Parameters

.. list-table::
   :header-rows: 1
   :width: 100%
   :widths: 20 10 70
   :class: table-wrap

   * - Parameter
     - Value
     - Description
   * - Script File
     - Filename (including path)
     - The name of the Shadert0y script
   * - Flip Video Y
     - Switch
     - Flips the video vertically
   * - Use Shader Alpha
     - Switch
     - Off = force alpha to 1.0 (opaque). On = keep shader alpha
   * - iChannel0
     - Selection
     - Select the source for input channel 0
   * - iChannel1
     - Selection
     - Select the source for input channel 1
   * - iChannel2
     - Selection
     - Select the source for input channel 2
   * - iChannel3
     - Selection
     - Select the source for input channel 3
   * - File 0
     - Filename (including path)
     - Image, video, or basic shader buffer
   * - File 1
     - Filename (including path)
     - Image, video, or basic shader buffer
   * - File 2
     - Filename (including path)
     - Image, video, or basic shader buffer
   * - File 3
     - Filename (including path)
     - Image, video, or basic shader buffer
   * - Speed
     - Float
     - Time multiplier. Negative values reverse time.
   * - Mouse X / Y
     - Float
     - Normalized mouse coordinates X / Y, 0.0 to 1.0
   * - Render Width / Height
     - Integer
     - Internal shader render width / height. 0 = automatic
   * - iParam0..7
     - Float
     - Custom shader uniforms


.. .. rubric:: Example

.. .. figure:: /images/effects_and_compositions/effects-flarefx_example-2612.webp
   :width: 365px
   :figwidth: 365px
   :align: left


----

.. |wikipedia_egl| raw:: html

   <a href="https://en.wikipedia.org/wiki/EGL_(API)" target="_blank">Wikipedia</a>

.. |wikipedia_opengl| raw:: html

   <a href="https://en.wikipedia.org/wiki/OpenGL" target="_blank">Wikipedia</>


.. [1] EGL is an interface between rendering :abbr:`API (Application Programming Interface)`\ s and the native platform windowing system. For more information see this |wikipedia_egl| article.

.. [2] OpenGL (Open Graphics Library) is a cross-language, cross-platform :abbr:`API (Application Programming Interface)` for rendering vector graphics. For more information see this |wikipedia_opengl| article.