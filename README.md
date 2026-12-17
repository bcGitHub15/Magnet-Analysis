# Magnet Mapping Analysis

12/17/26 Add search for an offset of the sensor array from the rotation axis. Test is done at inmost end of downstream data where Gordon says transverse gradients are greatest. Sought evidence for a component varying with angle twice as fast as the actual transverse field but found no evidence. Is a tiny (1 mT in Bu, 4 mT in Bv) component varying three times as fast that I cannot explain. Data are in the poorly named DownstreamCenter11_20_26-w86.ipynb notebook.

12/9/26 Added initial draft of comparison of analysis methods, Methods1.ipynb.

UPDATE 4/1/26

Updated analyses of the upstream and downstream center line data from the earlier maps emailed by Roshan. These are in UpstreamCenterMap11_20_26 and DownstreamCenterMap11_20_26 notebooks. While the upstream data look very nice and can almost certainly be well fit by a model with fixed probe mis-alignment, the downstream data have some issues, especially with the region round position 370 and above.

Added analyses of the special rotation maps taken in November 2026. These include a 0-330-0 map in 30° steps at 9 points in a region of high transverse field and a 7.5° map in a region of uniform field. They reveal problems with the rotational motion of the mapper in some detail. I also include an analytic model of the probe mis-orientation deduced from these maps.

Most important thing at the moment is the corrected version of my analysis of what we should expect to see from the probes in various states of the analysis as revealed by a good field model. This is in the notebook NewFredLines.ipynb. This looks in some detail at the issues that arise from mapping along two different axes especially in the presence of horizontal offsets.

Next thing is Gordon's take on a portion of the same problem. He got the offsets right but worked only in the trap coordinate frame. This is GordonLines.ipynb.

First thing is a model analysis of what to expect from a mapper that runs along 5 sets of lines each of which consists of two sections at 18° to each other. This is FredLines.ipynb. NOTE that I made a mistake with the size of translations and only moved the lines 3.9 *milli*meters instead of centimeters. This means that all the effects of translation are ten time smaller than we expect in the real system.

