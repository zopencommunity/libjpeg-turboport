Patches for the libjpeg-turbo port.

None required: libjpeg-turbo builds on z/OS with SIMD disabled. Its SIMD paths
are hand-written assembly for x86, Arm, PowerPC and MIPS, none of which apply
here, and the C fallback is complete.
