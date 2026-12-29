..  
   This document was developed primarily by a NIST employee. Pursuant
   to title 17 United States Code Section 105, works of NIST employees
   are not subject to copyright protection in the United States. Thus
   this repository may not be licensed under the same terms as Bluesky
   itself.

   See the LICENSE file for details.

.. _xrr:

X-ray Reflectivity
==================


Input files
-----------

At this time (January 2027), there are two ways of using files to
specify the parameters of an XRR scan.  

1. Spec macros of the sort that have always been used at BMM can be
   used to specify the details of the plan.  In that case, the XRR
   scan will proceed exactly the same as when Spec reads the same Spec
   macro file.

2. INI-style files can be used in a variety of ways.  It is possible
   to write an INI file that exactly replicates a Spec macro file.  in
   fact, the tool that reads the macro file can write the equivalent
   INI file to screen.  It is also possible to use the INI file to
   take advantage of features not readily available in Spec,
   including:

   i. per-step attenuator settings

   ii. per-step dwell time settings

   iii. computation of dwell time using a functional form


Old-style Spec macro
~~~~~~~~~~~~~~~~~~~~

Here is an example of a Spec macro file that has been used for years
at BMM with Spec.  This measures XRR from 0 to 9 degrees in eta.

The initial dwell time is 1 second per point.  The dwell time is then
stepped up by powers of 2 starting at 2.5 degrees, maxing out at 64
seconds after 8 degrees.

The attenuator settings are stepped down by increments of 1 attenuator
length at eta positions chosen in some manner.


.. code-block:: text
   :linenos:

     def refl_HfO_4nm '
     newfile s10_k157_4nm_502
     att6
     set wheel 6
     mv del 0.0 ; mv eta 0.00
     a2scan del 0.0 0.7 eta 0.0 0.35 35 1
     att5
     set wheel 5
     a2scan del 0.72 1.0 eta 0.36 0.5 14 1
     att4
     set wheel 4
     a2scan del 1.02 1.5 eta 0.51 0.75 24 1
     att3
     set wheel 3
     a2scan del 1.52 2.0 eta 0.76 1.0 24 1
     att2
     set wheel 2
     a2scan del 2.04 2.8 eta 1.02 1.4 19 1
     att2
     set wheel 2
     a2scan del 2.84 4.0 eta 1.42 2.0 29 1
     att1
     set wheel 1
     a2scan del 4.04 5.0 eta 2.02 2.5 24 1
     att0
     set wheel 0
     a2scan del 5.04 7.0 eta 2.52 3.5 49 2
     a2scan del 7.04 8.0 eta 3.52 4.0 24 4
     a2scan del 8.04 10.0 eta 4.02 5.0 49 8
     a2scan del 10.04 12.00 eta 5.02 6 49 16
     a2scan del 12.08 16.00 eta 6.04 8 49 32
     a2scan del 16.08 18.00 eta 8.04 9 24 64
     att6
     mv del 0; mv eta 0.0
     newfile lineup_s11
     shbclose
     '

There are several awkward things about this way of specifying the XRR
scan:

1. The points at which the attenuator setting needs to change are not
   the same as the points at which the dwell time or the eta step size
   need to change.  The macro is lengthy because a new ``a2scan`` is
   required each time any one of those three parameters needs to
   change.

2. The lines ``att#`` and ``set wheel #`` seem redundant.

3. Lines 18 and 21 seem redundant in that those two ``a2scans`` use
   the same settings for attenuator, dwell time, and step size.

4. Setting up a file requires quite a bit of arithmetic.  The values
   of delta and eta have to be specified correctly.  Also the number
   of points must be computed correctly to provide sensible step
   sizes.

5. The full XRR scan involves stitching together a sequence of
   ``a2scans``.  While this might be somewhat convenient given Spec's
   output file format, stitching together scans would be a
   post-processing burden using Bluesky.


INI-style input file
~~~~~~~~~~~~~~~~~~~~

The solution to most of the problems with the Spec macro involve
considering the scan to be a trajectory of points through a space
whose dimensions are eta, delta, dwell time, and attenuator setting.
Each part of the trajectory can be calculated independently and
provided as input to Bluesky's `scan_nd plan
<https://blueskyproject.io/bluesky/main/generated/bluesky.plans.scan_nd.html#bluesky.plans.scan_nd>`__.

Here is an INI-style input file that is a roughly equivalent to the
Spec macro above.


.. code-block:: ini
   :linenos:

     [scan]
     filename = s10_k157_4nm_502
     ​
     sample   = composition of stoichiometry
     prep     = how the film was prepared for measurement
     comment  = anything else about the sample
     ​
     eta      = 0.0    1.0    6.0    9.0
     steps    =    0.01   0.02   0.04
     ​
     [times]
     bounds   = 0  2.0  7  9
     start    = 1
     end      = 60
     function = exponential
  
1. This way of specifying the scan in eta (lines 8 and 9) will result
   in an eta trajectory identical to the Spec macro above.

2. Because attenuator settings are not specified at all in the file,
   per-step attenuator setting will be computed on-the-fly based on
   the intensity of the signal in the detector.  See :numref:`Section
   %s <per-step>` for details.

3. The dwell time at each point is 1 second at low angle and 60
   seconds at high angle (lines 13 and 14).  Between 2 and 7 degrees,
   the dwell time ramps up exponentially.  The eta grid computed by
   the ``eta`` and ``steps`` parameters (lines 8 and 9) will be used
   to determine the dwell time trajectory by comparing eta position to
   the ``bounds`` parameter (line 12).  The ramp (line 15) can also be
   ``linear`` or ``quadratic``.

4. Much of the complexity of the Spec macro file is mitigated by
   having different parameters defining the eta trajectory and the
   dwell-time trajectory.

5. By separating the step size specification from the dwell time
   specification, the complexity of the INI file is much reduced
   compared to that example Spec macro.  

6. Relying on the per-step attenuator (:numref:`see Section %s
   <per-step>`) adjustment further reduces the complexity of
   specifying the XRR scan..

The dwell time trajectories of these two examples are shown on the
left of :numref:`fig-time-trajectory`.



.. subfigure::  AB
   :layout-sm: AB
   :gap: 8px
   :subcaptions: above
   :name: fig-time-trajectory
   :class-grid: outline

   .. image:: _images/xrr/time_trajectory.png

   .. image:: _images/xrr/time_options.png

   (Left) Comparing the time trajectories of the Spec macro with the
   computed time trajectory from the examples above.  (Right)
   Comparing the three time trajectory options.



To finish this comparison of the two input file methods, here is a
valid INI style file which is completely equivalent to the Spec macro
above.  It is also equivalent in complexity.  The data measured in
|bsui| using this INI file will be measured identically to the
measurement made in Spec using that Spec macro file.

.. code-block:: ini

   [scan]
   filename = s10_k157_4nm_502
   
   eta        =  0.0000    0.3500    0.5000    0.7500    1.0000    1.4000    2.0000    2.5000    3.5000    4.0000    5.0000    6.0000    8.0000    9.0000
   steps      =       0.0100    0.0100    0.0100    0.0100    0.0200    0.0200    0.0200    0.0200    0.0200    0.0200    0.0200    0.0400    0.0400
   times      =       1.0000    1.0000    1.0000    1.0000    1.0000    1.0000    1.0000    2.0000    4.0000    8.0000   16.0000   32.0000   64.0000
   attenuator =            6         5         4         3         2         2         1         0         0         0         0         0         0



1. By removing the ``attenuator`` line, automated per-step attenuator
   settings (:numref:`see Section %s <per-step>`) would be enabled.

2. By removing the ``times`` line, automated per-step dwell time
   (:numref:`see Section %s <per-step>`) calculations would be
   enabled.

3. By removing the ``times`` line and adding a ``[times]`` block,
   computed dwell times would be enabled.  An advantage of computed
   dwell times |nd| compared to per-step |nd| is that time estimates
   can be made reliably.


.. admonition:: Future tech!
   :class: todo

   Other ways of specifying scan parameters |nd| even using a GUI |nd|
   are on the table.  This is what I have working in these early days
   of XRR with |bsui|.


Computing trajectories by hand
------------------------------

Example:

.. code-block:: python

   eta_array = numpy.arange(0, 5, 0.02)
   eta_trajectory = cycler(eta, eta_array)
   delta_array = 2*eta_array
   delta_tractory = cycler(delta, delta_array)
   xrr_trajectory = eta_trajectory + delta_trajectory

   # somehow determine time_trajectory then
   xrr_trajectory = eta_trajectory + delta_trajectory + time_trajectory


.. todo::

   Explain in :numref:`Section %s <xrr_scan>` how to use a hand-made
   trajectory in an XRR scan.


.. _per-step:

Per-step attenuator and dwell time
----------------------------------

While the Spec macro and INI-style input files allow you to explicitly
set the trajectories of the dwell time and the attenuator settings, it
is also possible to have those determined on-the-fly in response to
the signal intensity.

This is done using a Bluesky `per_step hook
<https://blueskyproject.io/bluesky/main/plans.html#customize-step-scans-with-per-step>`__. For
an XRR scan, this means that every time the eta and delta motors are
moved, the scan will pause to make a short measurement of the
intensity on the Mythen (or Eiger) detector in the new position.

:attenuator:
  Depending on the strength of that signal, the attenuator can be
  adjusted by inserting or removing a layer of attentuation, as needed.

:dwell time:
   The signal strength measurement can also be used to modify the dwell
   time in an effort to control the statistical quality of each data
   point.  If the signal is low, then a longer dwell time will be used.
   This is particularly useful for measuring the troughs of reflectivity
   fringes, which might be decades lower in intensity that the peaks of
   the surrounding fringes.

This process is rather straightforward for attenuator adjustments and
works quite well.  The attenuator setting using this per-step
adjustment will change more often than in the example Spec macro
above.  In practice, that is fine.  The attenuator setting is recorded
for each data point and can be used point-by-point when reducing the
measured data to an XRR spectrum.

The process is more complicated for automated dwell time adjustment.
At higher angles, when the signal is quote small, the variance in the
signal measured during the short per-step process can be very high.
This results in very large variance in dwell times.

To mitigate the problem, the short, per-step measurement time is
increased as a function of eta.  At low angle, the per-step
measurement time is around 0.1 seconds.  This per-step measurement
time grows to 2 seconds at high angle.  This is shown in
:numref:`Figure %s <fig-sigmoid>`.

.. _fig-sigmoid:
.. figure:: _images/xrr/sigmoid.png
   :target: _images/sigmoid.png
   :width: 70%
   :align: center

   Sigmoidal growth of per-step measurement time as a function of eta
   position, using the default parameters.

While 2 seconds might seem like a long per-step pause, measurement
times at high angles tend to be 30 to 60 seconds in typical XRR scans.
2 seconds is a reasonable cost if the statistical quality of the data
can be improved.

.. caution:: The sigmoidal ramp for per-step measurement time is as
	     yet untested.

The parameters of the sigmoid function are adjustable.  Attributes of
the XRR Helper object, discussed in the next section, can be used to
refine how the sigmoid is computed.  Other parameters are used to
determine the attenuator and dwell time response.  See :numref:`Table
%s <per_step_table>`.





The XRRHelper object
--------------------

The XRRHelper object provides tooling for preparing your input for the
XRR measurement.  Here are examples for how to read a Spec macro file and
a new-style INI file:


.. code-block:: python

   xrrscan = XRRHelper()
   xrrscan.spec2trajectory('path/to/refl_HfO_4nm.mac')

The on-screen message will tell you: ``This is an
eta/delta/time/attenuator trajectory``, indicating that the
trajectories of eta, delta, dwell time, and attenuator setting have
all been specified by the macro file.


.. code-block:: python
		
   xrrscan = XRRHelper()
   xrrscan.ini2trajectory('path/to/refl_HfO_4nm.ini')

The on-screen message will tell you: ``This is an eta/delta/time
trajectory``, indicating that the trajectories in eta, delta, and dwell
time are set, but that attenuator settings will be determined
on-the-fly.


After importing a file, you can look at a report on the status of the
XRRHelper object:

.. code-block:: python

   xrrscan.status()

After importing the example INI file, this will print a report to the
screen that looks something like this (albeit with a bit of color).


.. code-block:: text

   file stub = s10_k157_4nm_502                        
   uid =                                               
   sample   = composition of stoichiometry
   prep     = how the film was prepared for measurement
   comment  = anything else about the sample

                                                       
   input parameters from "refl_HfO_4nm.ini"            
     eta boundaries: [0.0, 1.0, 6.0, 9.0]              
     eta steps: [0.01, 0.02, 0.04]                     
     times: None                                       
     attenuator: None                                  
                                                       
   meaurement trajectories:                            
     per-step attenuator: True                         
     per-step dwelltime: False                         
     eta:        0.0 to 9.0, 426 points                
     delta:      0.0 to 18.0, 426 points               
     dwelltime:  1.0 to 60.0, 426 points               
     estimated time 1.7 hours                          
                                                       
   functional time parameters:                         
     in use                                            
     bounds: [0.0, 2.0, 7.0, 9.0]                      
     start: 1.0    end: 60.0                           
     function: exponential                             
                  
   per-step parameters:
     probe time parameters: short/long = 0.1/2.0, centroid = 5.0 
     count target for dwell time:  1000 counts
     attenuator triggers: 70000 / 10000 counts



The parameters of the per-step determination of attenuator setting and
dwell time can be refined.  For example:

.. code-block:: python

   xrrscan.target = 2000


.. table:: Per-step parameters for dynamic adjustment of attenuator
	   settings and dwell time
   :name: per_step_table

   ======================  ========================  =========  ================== 
    attribute               description               default    units
   ======================  ========================  =========  ================== 
    ``xrrscan.high``        high attenuator trigger   70000      counts
    ``xrrscan.low``         low attenuator trigger    10000      counts
    ``xrrscan.target``      dwell time count target   1000       counts
    ``xrrscan.shorttime``   minimum probe time        0.1        seconds
    ``xrrscan.longtime``    maximum probe time        2.0        seconds
    ``xrrscan.centroid``    sigmoid centroid          5.0        degrees in eta
   ======================  ========================  =========  ================== 
   

Here is the example input file from above, with the ``[per_step]]``
block used to set the per-step parameters from :numref:`Table %s
<per_step_table>`

.. code-block:: ini
   :linenos:

      [scan]
      filename  = s10_k157_4nm_502
      
      sample    = this is my favorite sample
      prep      = it was made in the best possible way
      comment   = here are some more facts about my samples
      
      eta       = 0.0    1.0    6.0    9.0
      steps     =    0.01   0.02   0.04
      
      [times]
      bounds    = 0  2.0  7  9
      start     = 1
      end       = 60
      function  = exponential
      
      [per_step]
      target    = 1000
      high      = 70000
      low       = 10000
      shorttime = 0.1
      longtime  = 2.0
      centroid  = 5.0
      
.. note::

   If the ``[times]`` and ``[per_step]`` blocks are not specified in
   the INI file, the default values will be used.

.. todo::

   Explain in :numref:`Section %s <xrr_scan>` how to use the
   XRRHelper in an XRR scan.


.. _xrr_scan:

Running an XRR scan
-------------------


.. admonition:: Coming soon!
   :class: note

   A useful XRR scan plan was made to work in October 2026 and will
   be put to use for real measurements for the first time in
   February 2027.  Details about how this works will be provided soon.
