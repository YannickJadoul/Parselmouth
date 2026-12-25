Measuring delay with cross-correlation
======================================

Cross-correlation compares two signals at different relative time shifts.
For example, the location of its maximum can help estimate the delay between
two recordings of the same signal.

The following example uses two synthetic mono sounds, sampled at the same
rate. The second contains a copy of the first pulse delayed by 320 samples
(20 milliseconds at 16000 Hz). No audio files or sound device are needed.

.. doctest::

    >>> import numpy as np
    >>> import parselmouth
    >>> from parselmouth.praat import call
    >>> fs = 16000
    >>> reference = np.zeros(fs // 4)
    >>> pulse = np.exp(-0.5 * (np.arange(-160, 161) / 30)**2)
    >>> reference[1000:1321] = pulse
    >>> shift_samples = 320
    >>> delayed = np.zeros_like(reference)
    >>> delayed[shift_samples:] = reference[:-shift_samples]
    >>> first = parselmouth.Sound(reference, sampling_frequency=fs)
    >>> second = parselmouth.Sound(delayed, sampling_frequency=fs)

Use ``Sound.cross_correlate`` to obtain the correlation as another
``Sound`` object. Select normalized amplitude scaling so that identical
signals at their best alignment have a correlation close to 1.

.. doctest::

    >>> correlation = first.cross_correlate(
    ...     second, scaling=parselmouth.AmplitudeScaling.NORMALIZE)

To extract the height and location of the highest positive peak, use
Praat's ``Get maximum`` and ``Get time of maximum`` commands via
``parselmouth.praat.call``. The search interval below is limited to
lags from -0.05 to 0.05 seconds. The final argument requests the same
sinc interpolation (depth 70) as the corresponding Praat commands.

.. doctest::

    >>> peak = call(correlation, "Get maximum", -0.05, 0.05, "Sinc70")
    >>> lag = call(correlation, "Get time of maximum", -0.05, 0.05, "Sinc70")
    >>> print(f"Peak: {peak:.3f}")
    Peak: 1.000
    >>> print(f"Delay: {lag:.3f} s")
    Delay: 0.020 s

In this example, a positive lag means the second sound is delayed relative
to the first. Reversing the arguments reverses the sign of the lag:

.. doctest::

    >>> reversed_correlation = second.cross_correlate(
    ...     first, scaling=parselmouth.AmplitudeScaling.NORMALIZE)
    >>> lag = call(reversed_correlation, "Get time of maximum",
    ...            -0.05, 0.05, "Sinc70")
    >>> print(f"Delay: {lag:.3f} s")
    Delay: -0.020 s

Unlike ``correlation.values.max()``, the Praat command can interpolate
between samples and can restrict the search to a range of lags. Choose the
lag range to suit your recordings; periodic sounds or unrelated signals
may have multiple peaks, and the highest one need not describe a unique delay.
