Design and test acquisition first, as it's tough.

+/- 100 Hz freq offset est range

1:4 pilot symbol insertion rate, this will ease freq offset estimation requirements and make p(sync) higher, and let us track Doppler > 2 Hz, at the expense of some syncronisation loss.  It will also reduce error floor we are seeing on 1Hz fading using current 1 in 8 pilot insertion rate.

One or two (<=40ms) codec frame (short) LDPC code, this will minimise latency, simplify packing/unpacking
at the expense of some coding gain.  It will allow single frame sync, and greatly speed sync by reducing need for complex state machines to evaluate sync state.  Combined with better freq offset acquisition, less delay in syncing.

Aim for 600 bits/s speech codec to keep SNR down but using NN codec for > 700C speech quality.
