.. meta::

   :description: Kdenlive Video Effects - GPS Text
   :keywords: KDE, Kdenlive, video editor, help, learn, easy, effects, filter, video effects, generate, gps_text

.. metadata-placeholders

   :authors: - Bernd Jordan (https://discuss.kde.org/u/berndmj)

   :license: Creative Commons License SA 4.0

.. ..versionchanged:: 26.08
   new font options

GPS Text
========

.. figure:: /images/effects_and_compositions/effects-gps_text-2608.webp
   :width: 365px
   :figwidth: 365px
   :align: left
   
.. sidebar:: |kdenlive-show-video| GPS Text

   :**Status**:
      Maintained
   :**Keyframes**:
      Yes
   :**Source library**:
      MLT
   :**Source filter**:
      gpstext
   :**Available**:
      |linux| |appimage| |windows| |apple|
   :**On Master only**:
      No
   :**Known bugs**:
      No

.. rst-class:: clear-both


.. rubric:: Description

This effect/filter overlays GPS-related text onto the image source. **GPS Text** will search for keywords in the text to be overlaid and will replace those keywords on a frame-by-frame basis. It is based on the :doc:`/effects_and_filters/video_effects/generate/dynamic_text` effect/filter.


.. rubric:: Parameters

.. list-table::
   :header-rows: 1
   :width: 100%
   :widths: 25 10 65
   :class: table-wrap

   * - Parameter
     - Value
     - Description
   * - Text
     - String
     - The text to be displayed. You can add any other text between keywords.
   * - <select a keyword>
     - Selection
     - Select the keyword to add to the :guilabel:`Text` field. Keywords must be enclosed in '#'.
   * - GPS File
     - File
     - The full path of file containing location (GPS) data. Supported extensions are ``.gpx`` and ``.tcx``.
   * - Time offset in seconds
     - Integer
     - An offset to be added to the video file to match it to the GPS track. Most of the time this will at least need to be set to the timezone difference between the two files plus some seconds if the video recording device is not precisely set to the correct time. GPS time is always exact and in UTC\ [#]_. Use positive values if GPS is ahead of video, and negative otherwise.
   * - Smoothing level
     - Integer
     - Determines how many GPS points to smooth in order to eliminate GPS errors. A value of 0 only exposes the raw values from the file. A value of 1 does not smooth locations, it only calculates the extra fields (speed, distance, etc) it also interpolates missing values for **heart rate** and **altitude**.
   * - Updates per second
     - Integer
     - Controls how many times per second the GPS text is updated on video (interpolated). A value of 0 will only update text when a real GPS point has been recorded.
   * - Font Family / Size / Style / Weight
     - Selection / Integer
     - Select the font and its attributes for the text. **Font Weight** seems to behave differently depending on the selected font family.
   * - Outline Width
     - Integer
     - Set the width of the outline in pixels to 0, 1, 2 or 3
   * - Underline
     - Switch
     - Enables underlined text
   * - Strikethrough
     - Switch
     - Enables strikethrough text
   * - Padding
     - Integer
     - The number of pixels to pad the background rectangle beyond the edges of text
   * - Horizontal / Vertical Alignment
     - Selection
     - Set the horizontal and vertical alignment within the geometry rectangle
   * - Opacity
     - Integer
     - Controls the opacity of the text to allow for blending
   * - X / Y / W / H / Align / Scale
     - 
     - X and Y coordinates, Width and Height, Alignment, and Scale of the overlay rectangle. You can use these parameters to fine tune the position and size of the overlay.
   * - Foreground / Background / Outline Color
     - Picker
     - Specify the colors for the text, the background rectangle defined by :guilabel:`Padding` and the outline color (if :guilabel:`Outline Width` is greater than 0).

.. rst-class:: clear-both


The following keywords are available:

.. list-table::
   :width: 100%
   :widths: 20 20 60
   :class: table-wrap

   * - GPS latitude
     - #gps_lat#
     - Displays the GPS latitude value
   * - GPS longitude
     - #gps_lon#
     - Displays the GPS longitude value
   * - GPS altitude
     - #gps_elev#
     - Displays the GPS altitude or elevation value
   * - GPS speed
     - #gps_speed#
     - Displays the GPS speed
   * - Distance so far
     - #gps_dist#
     - Displays the total distance so far
   * - Date and time of current GPS point
     - #gps_datetime_now#
     - Displays the date and time of current GPS point shown
   * - Date and time of current frame in video file
     - #file_datetime_now#
     - Displays the date and time of current frame in video file
   * - Heart rate
     - #gps_hr#
     - Displays the heart rate (if present in GPS file)
   * - Current GPS_bearing
     - #gps_bearing#
     - Displays the current GPS bearing in degrees from 0 to 360
   * - Current GPS direction
     - #gps_compass#
     - Displays the current GPS direction (8 divisions: N, NE, E, etc)
   * - GPS altitude gain so far
     - #gps_vdist_up#
     - Displays the total GPS altitude gain so far
   * - GPS altitude loss so far
     - #gps_vdist_down#
     - Displays the total GPS altitude loss so far
   * - Distance travelled uphill
     - #gps_dist_uphill#
     - Displays the total distance travelled uphill so far
   * - Distance travelled downhill
     - #gps_dist_downhill#
     - Displays the total distance travelled downhill so far
   * - Distance travelled on flat area
     - #gps_dist_flat#
     - Displays the total distance travelled on flat area so far
   * - (bike) cadence (rpm)
     - #gps_cadence#
     - Displays the bike cadence (in revolutions per minute)
   * - Ambient temperature
     - #gps_temperature#
     - Displays the ambient temperature (<atemp> in :file:`.gpx`)
   * - Power in Watts
     - #gps_power#
     - Displays the power in Watts
   * - Gradient of GPS track
     - #gps_grade_percentage#
     - Displays the gradient of GPS track (computed from GPS and #gps_elev#)
   * - Gradient of GPS track in degrees
     - #gps_grade_degrees#
     - Same as above but converted to degrees


.. .. versionadded:: 26.12 Additonal formatting options

**Additional formatting options:**

* Time-based keywords can include a ``strftime``\ [#]_ format string to customize the output and a number (representing seconds) preceded by '+' or '-' which will offset the actual time. For example, ``#gps_datetime_now %I:%M:%S %p +3600#`` shows only the time in 12-hour format, offset by 1 hour.

* Speed and distance keywords may include an extra format keyword to convert the value to metric/imperial units. Default is meters and km/h respectively.

* An extra word "RAW" (uppercase!) can be added to the keyword to display the unchanged value from the file. If a keyword cannot produce valid data, it will print "--".

* Keywords returning numeric values can use the extra word "decimals" to forcefully set a specific number of decimals (0-9). Example: #gps_speed decimals 3#.

* Time-based keywords can include a *strftime* format string to customize the output and a number (representing seconds) preceded by '+' or '-' which will offset the actual time. For example,  "#gps_datetime_now %I:%M:%S %p +3600#" shows only the time in 12-hour format, offset by 1 hour.

* The :code:`speed` keyword can have an extra "vertical" or "3D" word as a format to show vertical speed, and 3D speed (takes into account altitude).

* Speed and distance keywords may include an extra format keyword to convert the value to metric/imperial units. Default is meters and km/h respectively.

* Computed values are calculated since beginning of GPS file or since "gps_processing_start_time" property, if set.

* Temperature can include the extra uppercase letter "F" or "K" to convert degrees Celsius (default) to Fahrenheit or Kelvin respectively.

* The '#' may be escaped with '\\'.


**Supported formats:**

* Distance: **m**\|\ **meter**, **km**\|\ **kilometer**, **mi**\|\ **mile**, **ft**\|\ **feet**, **nm**\|\ **nautical**
* Speed: **ms**\|\ **m/s**\|\ **meters**, **km**\|\ **km/h**\|\ **kilo**, **mih**\|\ **mi/h**\|\ **mileh**, **fts**\|\ **ft/s**\|\ **feet**, **kn**\|\ **nm/h**\|\ **knots**.

.. from the mlt filter page: Computed values are calculated since beginning of GPS file or since "gps_processing_start_time" property, if set.



----

.. |wiki_UTC| raw:: html

   <a href="https://en.wikipedia.org/wiki/Coordinated_Universal_Time" target="_blank">this article about UTC</a>

.. |possible_formats| raw:: html

   <a href="https://strftime.org/" target="_blank">possible formats</a>


.. [#] UTC is short for Coordinated Universal Time and is the primary time standard by which the world regulates clocks and time. See |wiki_UTC| on Wikipedia for more details.

.. [#] See this list of |possible_formats|.
