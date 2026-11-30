Structural Analysis Models {#structural_analysis_models}
========================================================

## Crossbeam model

XBRate uses a two-dimensional frame to compute crossbeam demands. The lower
cross beam is modeled as a straight horizontal line of beam elements.
The beam ends and column connections define joints along this line. The model
adds joints at the bearings when live loads are applied through the
bearings and can add joints where the beam stiffness changes.

Columns are vertical frame members with constant axial and flexural stiffness
based on their material and section properties. A fixed column base restrains
translation and rotation. A pinned base releases rotation, and a pinned column
top releases the member end moment at the beam connection.

The model applies lower cross beam and upper crossbeam self-weight and permanent
superstructure reactions to the lower crossbeam. XBRate places rating points of interest
on the beam elements to recover demands at the corresponding section stations.
At a beam end without a column connection, the section moment is taken as zero
for a load case without an applied end couple. When a couple is applied at
that end, XBRate uses the computed moment.

## Live load application

XBRate places wheel-line loads directly on the beam elements when the live
load application is set to the crossbeam. For bearing application, XBRate
places them on a separate horizontal frame above the crossbeam. Vertical "columns"
that represent girders, deliver reactions at the bearings and release moment at the
crossbeam connection of each vertical "column". See
[Live Load Transfer Model](@ref liveload_transfer_model) for an illustration.

## Variable crossbeam stiffness

XBRate approximates the crossbeam stiffness as piecewise constant. It starts with
the ends and the vertices of the Stage 1 top and bottom profiles, then
evaluates the Stage 2 section depth at those stations. If the depths are
equal within numerical tolerance, XBRate uses a single stiffness for
the entire crossbeam.

For a variable-depth crossbeam, XBRate checks each interval between adjacent profile
stations. It bisects the interval if the absolute difference between the two
end depths exceeds 5% of their average. XBRate repeats the check on each half, up to
five levels of bisection per original interval, and stops splitting an interval when
its length is at most twice the crossbeam joint tolerance. A stiffness break within the joint
tolerance of an adjacent joint is omitted from the finite-element mesh to
avoid creating a short element.

Each beam element uses the stiffness of the interval that contains its midpoint. XBRate
calculates EA and EI from the concrete modulus and the Stage 2 section properties
at the interval midpoint. All elements assigned to the same interval share those
stiffness values.