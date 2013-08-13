## Code layout

This provides a small description of the  clBLAS directories: 

<pre>
clFFT/

+---client                     Benchmarking program 
+---include                    Internal header files
+---library                    Main sources for fft library
+---scripts
|   \---perf                   Python performance scripts to graph performance
+---statTimer                  Timing library that supports timing OpenCL events
\---tests
    \---library                Main testing library based upon googletest
</pre>