If we can write the decision making into our software using game/description theory algorithm, I believe we will achieve a higher score on average.

https://en.wikipedia.org/wiki/Risk_aversion_(psychology)

Ideas:

Since this equations will be very compute intensive we should look into using the GPUs as I understand GPU are only good for parallel processing of floating point operations. Pipeline design of the GPU work load and the procedural processing on the multiple CPUs is an important aspect. I know the theory but can't say that I am proficient at this.

Also, we should look at a state machine model for the 2nd qualifying task. I am ignoring phase two since there is no reason to spend much time on it until we qualify.

One thing I noticed in stage two was they may change the friction coefficient ( of what the floor), size and dimensions, etc. of final arena. Not clear if this is also to be done for the qualifying run.

"no CUDA but OpenCL is available on Core i7" -http://stackoverflow.com/questions/30820064/can-i-run-cuda-or-opencl-on-intel-processor-graphics-i7-3rd-or-4rd-genration

External References - 

* [Optimal Continuous Path Planning for Seven-Degrees-of-Freedom Robots](http://manufacturingscience.asmedigitalcollection.asme.org/article.aspx?articleid=1446831)
* [Real-time Optimization-based Planning in Dynamic Environments using GPU](http://gamma.cs.unc.edu/ITOMP/icra13.pdf)