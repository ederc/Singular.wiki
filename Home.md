This is a short overview of how to use signature-based Gröbner basis algorithms within Singular:

In this fork of Singular's master repository we have implemented 4 very efficient signature-based Gröbner basis algorithms. Those are all found in one branch, namely `spielwiese` which will shortly become the official branch of Singular and is the current development branch: All those variants are based on Faugère's F5 Algorithm, whereas various optimizations are done. Besides providing different variants of implementing signature-based criteria to discard useless critical pairs, we have generalized the computations to work not only in an incremental way. For this we have chosen the induced Schreyer ordering on the signatures, which turns out to be the most efficient one for a wide class of examples we have tested. 

**UPDATE** On May 31, 2012 we have added the branch `ssg` from Vasily Galkin's fork of this repository: [https://github.com/galkinvv/Singular-f5-like](https://github.com/galkinvv/Singular-f5-like). This includes a quite simple implementation of Arri's signature-based algorithm, its inner workings is explained in [this preprint](http://arxiv.org/abs/1205.6050). Moreover, Eder has added a new version of Galkin's algorithm to the `sba-ssg` branch, namely a non-incremental version of his algorithm using the induced Schreyer ordering on the signatures.

See the [usage page](https://github.com/ederc/Sources/wiki/Usage) for more information on how you can use the algorithms in Singular.

Note that this code is still experimental and thus not part of the official Singular releases up to now. Note that there are still some memory leaks we need to close. We are still in the process of optimizing code and fixing bugs, so feel free to send bug reports to ederc{{at}}mathematik{{dot}}uni-kl{{dot}}de.

Note that we try to rebase this fork on Singular's current developer versions every couple of days, still be aware that there can be some delay. 