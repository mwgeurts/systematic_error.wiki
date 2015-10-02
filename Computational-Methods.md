The following sections demonstrate the algorithms used for computing field comparison metrics of the ViewRay Field Uniformity-Timing Check application.

## Contents

* [Gamma Computation](#gamma-computation)

## Gamma Computation

Gamma analysis is performed based on the formalism presented by D. A. Low et. al., [A technique for the quantitative evaluation of dose distributions.](http://www.ncbi.nlm.nih.gov/pubmed/9608475), Med Phys. 1998 May; 25(5): 656-61.  In this formalism, the Gamma quality index *&gamma;* is defined as follows for each point along the measured profile *R<sub>m</sub>* given the reference profile *R<sub>c</sub>*:

*&gamma; = min{&Gamma;(R<sub>m</sub>,R<sub>c</sub>}&forall;{R<sub>c</sub>}*

where:

*&Gamma; = &radic; (r^2(R<sub>m</sub>,R<sub>c</sub>)/&Delta;d<sub>M</sub>^2 + &delta;^2(R<sub>m</sub>,R<sub>c</sub>)/&Delta;D<sub>M</sub>^2)*,

*r(R<sub>m</sub>,R<sub>c</sub>) = | R<sub>c</sub> - R<sub>m</sub> |*,

*&delta;(R<sub>m</sub>,R<sub>c</sub>) = Dc(R<sub>c</sub>) - D<sub>m</sub>(R<sub>m</sub>)*,

*D<sub>c</sub>(R<sub>c</sub>)* and *D<sub>m</sub>(R<sub>m</sub>)* represent the reference and measured signal at each *R<sub>c</sub>* and *R<sub>m</sub>*, respectively, and

*&Delta;d<sub>M</sub>* and *&Delta;D<sub>M</sub>* represent the absolute and Distance To Agreement Gamma criterion (by default 2%/1mm), respectively.  

The absolute criterion is typically given in percent and can refer to a percent of the maximum dose (commonly called the global method) or a percentage of the voxel *R<sub>m</sub>* being evaluated (commonly called the local method).  The application is capable of computing gamma using either approach, and can be set when calling `CalcGamma` by passing a boolean value of 1 (for local) or 0 (for global).  By default, the global method (0) is used.

The computation applied in this application is the 1D algorithm, in that the distance to agreement criterion is evaluated only along the dimension of the reference profile when determining *min{&Gamma;(R<sub>m</sub>,R<sub>c</sub>}&forall;{R<sub>c</sub>}*. To accomplish this, the reference profile is shifted relative to the measured profile using linear 1D GPU (when available) interpolation.  For each shift, *&Gamma;(R<sub>m</sub>,R<sub>c</sub>}* is computed, and the minimum value *&gamma;* is determined.  

To improve computation efficiency, the computation space *&forall;{R<sub>c</sub>}* is limited to twice the distance to agreement parameter.  Thus, the maximum "real" Gamma index returned by the application is 2.