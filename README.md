# Signal Lab — Digital Signal Processing

A desktop workbench for inspecting PCM audio and evaluating digital filters. The entire processing pipeline runs locally in Java 17; no native DSP library, service, account or model is required.

> Documentation staged. The source distribution, executable and captured media are not yet present in this repository.

## Run

Once the distribution is uploaded, install Java 17 or later. Double-click `run.bat` on Windows or run `sh run.sh` on Linux/macOS. Alternatively:

```sh
java -jar dist/app.jar
```

The application starts with a deterministic four-second signal containing a noise-only prefix, 440 Hz and 1760 Hz components and a chirp. Open your WAV, select a filter, and click **Process original**. The original is never replaced in memory by a filter result. Choose Original or Processed before playback. Export explicitly to a WAV file; existing files require confirmation.

## Processing contract

| Stage | Implementation |
|---|---|
| Input | Java Sound conversion to signed little-endian PCM16; interleaved float samples |
| Spectrum | Iterative radix-2 Cooley–Tukey FFT, bit reversal, Hann window, 4096 samples |
| Spectrogram | 512-point FFT, at most 320 time columns; linear frequency axis |
| Low / high pass | Second-order Butterworth biquad, independent state per channel |
| Band pass | Cascaded high-pass and low-pass sections |
| Noise reduction | Noise-prefix magnitude estimate, spectral subtraction, Hann overlap-add with normalization |
| Output | Saturating PCM16 conversion and WAV writer |

For an N-point transform, bin k represents `k * sampleRate / N` Hz. Spectrum magnitude uses a Hann-window amplitude approximation; it is not a calibrated sound-pressure-level measurement. The plotted spectrum is a fixed interior window, not an average of the entire recording. Stereo visualization averages channels, while filtering preserves each channel.

The noise reducer assumes the initial selected interval contains stationary noise, not wanted signal. It uses 1024-sample frames, 50% overlap and a minimum gain of 0.08. A poor noise profile may distort desired audio; listen and compare before exporting.

## Distribution layout

```
src/main/java/Signal.java    PCM, FFT, filters, overlap-add
src/main/java/Main.java      Swing views and background processing
src/main/java/Ui.java        local UI helpers
src/test/java/SmokeTest.java numerical and WAV regression checks
dist/app.jar                runnable distribution
docs/media/                 actual application captures
```

Heavy processing and audio device initialization run outside the Swing event thread. FFT scratch buffers are reused during denoising; waveform envelopes are downsampled to at most 2400 bins once per result; the spectrogram is cached as a raster. Redrawing a waveform therefore does not reread all source samples. Input is bounded to 12 million interleaved samples, 8–192 kHz and 1–8 channels. Memory use scales with the selected audio; this is not a streaming editor for multi-hour files.

## Verification

The distribution includes `test.sh` and `test.bat` for rebuilding and running regression tests. Coverage includes FFT inversion, frequency peak accuracy, filter attenuation, denoising finite values, WAV round-trip and spectrogram dimensions. The local verification log records the actual test run, not a cross-machine performance promise. The GitHub workflow is configured for JDK 17 on Linux and Windows but has not been run here.

## Boundaries

No MP3 codec dependency, arbitrary plug-ins, real-time microphone processing or audio hardware emulation. Playback depends on Java Sound and an available local audio device; the audio device was not available in the test environment. Windows execution has not been tested locally. This is an engineering workbench, not a professional restoration or mastering product.

## Launch diagnostics

The compiled distribution targets Java 17 bytecode. Windows `run.bat` honors `JAVA_HOME` and writes `last-run.log`; `diagnostico.bat` records startup diagnostics. Java 21 on Linux was used for local regression runs; native Windows and Java 17 runtime execution remain unverified.
