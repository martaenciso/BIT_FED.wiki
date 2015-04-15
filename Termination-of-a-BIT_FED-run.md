1. Why automatic ending is cool: elimination of user subjectivity & consistent criterium

2. How BIT_FED does it: **SelectSnapshots.f90**. We will take the example with _cas_=1 (selecting bins above a certain probability) and _forever_=1 (eliminating bins already launched from). You can know more about these options here.

   a. For each epoch, BIT_FED starts randomly selecting snapshots from bins that have not been spawned from before (ie. each bin can only be relaunched once).

   b.