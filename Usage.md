You can use signature-based Gröbner basis algorithms in Singular in the following way:

The main command is `sba(ideal i, int inc, int crit)`, whereas the last two parameters are optional.
All in all you have access to 4 different variants of signature-based computations:

1. An optimized, incremental F5 Algorithm using Faugère's criteria is called by `sba(i,1,0)`. This variant is also the standard signature-based algorithm used, that means you can use the short call `sba(i)`.

2. An incremental implementation of Arri's version of F5. This variant is called by `sba(i,1,1)`.

3. A non-incremental variant of Faugère's F5 Algorithm using the induced Schreyer ordering on the signatures. This is available via `sba(i,0,0)`.

4. A non-incremental (induced Schreyer ordering) variant of Arri's version of F5 is started by `sba(i,0,1)`.

5. An incremental version of Galkin's signature-based algorithm ssg is called by `sba(i,1,2)` (implementation by Vasily Galkin). 
**Note:** This variant is only available in the branch `ssg`.

6. A non-incremental version of Galkin's signature-based algorithm using the induced Schreyer ordering on the signatures is available via `sba(i,1,3)` (implementation by Christian Eder based on the incremental implementation of Vasily Galkin). 
**Note:** This variant is only available in the branch `ssg`.