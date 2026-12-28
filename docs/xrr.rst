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

   iii. functional dwell time trajectories


Here is an example of a Spec macro file.  This measures from 0 to 9
degrees in eta.  

The initial dwell time is 1 second per point.  The dwell time is then
stepped up by powers of 2 starting at 2.5 degrees, maxing out at 64
seconds after 8 degrees.

The attenuator settings are stepped down by increments of 1 attenuator
length at eta positions chosen in some manner.


.. code-block:: text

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

Here is a roughly equivalent INI-style input file.  This makes the
identical steps in angle.

Because attenuator settings are not specified at all in the file,
per-step attenuator setting will be computed on-the-fly based on the
intensity of the signal in the detector.

The dwell time at each point is 1 second at low angle and 60 second
at high angle.  Between 2 and 7 degrees, the dwell time ramps up
exponentially.  The ramp can also be ``linear`` or ``quadratic``.


.. code-block:: ini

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


Note that both ways of specifying the scan will result in identical
eta trajectories.  

Also note that much of complexity of the Spec macro file is due to
the fact that changes in eta step size, dwell time, and attenuator
setting happen at different values of eta.  Accommodating the
different behaviors of those parameters is why the Spec macro requires
so many ``ascan`` specifications.

By separating the step size specification from the dwell time
specification, the complexity of the INI file is much reduced compared
to that example Spec macro.  Relying on the per-step attenuator
adjustment further reduces the complexity of specifying the XRR scan..

Here is a comparison of the dwell time trajectories of these two examples:


.. _fig-time_trajectory:
.. figure:: _images/xrr/time_trajectory.png
   :target: _images/time_trajectory.png
   :width: 70%
   :align: center

   Comparing the time trajectories of the Spec macro with the computed
   time trajectory from the examples above.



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



Simply by removing the ``attenuator`` line, automated per-step
attenuator settings would be enabled,

By removing the ``times`` line, automated per-step dwell time
calculations would be enabled.

By removing the ``times`` line and adding a ``[times]`` block,
computed dwell times would be enabled.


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
all be specified by the macro file.


.. code-block:: python
		
   xrrscan = XRRHelper()
   xrrscan.ini2trajectory('path/to/refl_HfO_4nm.ini')

The on-screen message will tell you: ``This is an eta/delta/time
trajectory``, indicating that the trajectories in eta, delta, and dwell
time are set, but that attenuator setting will be determined
on-the-fly.


After importing a file, you can look at a report on the status of the
XRRHelper object:

.. code-block:: python

   xrrscan.status()

This will print a report to the screen that looks something like this
example made after importing the INI file:


.. code-block:: text

   file stub = s10_k157_4nm_502                        
   uid =                                               
   sample = composition of stoichiometry
   prep = how the film was prepared for measurement
   comment = anything else about the sample

                                                       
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
