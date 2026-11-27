# FIR Low-Pass Filter Design Using Hamming & Hanning Windows (MATLAB) 📉

Design, frequency-domain analysis, and speech-signal evaluation of **linear-phase FIR Low-Pass Filters** using **Hamming** and **Hanning** windows in **MATLAB**, developed for Digital Signal Processing (DSP) at **COMSATS University Islamabad**.

![Filter Output Plots](output.jpg)

## 🎯 Specifications

- **Passband Edge Frequency:** $\omega_p = 0.2\pi$ rad/sample
- **Stopband Edge Frequency:** $\omega_s = 0.3\pi$ rad/sample
- **Filter Length:** $M = 41$ (Order $N = 40$), with comparative study across $M \in \{21, 41, 81\}$
- **Test Signal:** Recorded speech sample (`voice.wav`, $f_s = 16\text{ kHz}$)

## 📊 Window Comparison

| Metric | Hamming Window | Hanning Window |
| :--- | :--- | :--- |
| Main-Lobe Width | Narrow | Wider |
| Side-Lobe Attenuation | ~53 dB | ~44 dB |
| Transition Bandwidth | Sharper | Smoother |
| Audio Output | Clear, minimal ringing | Smooth, slightly mellow |

## 🚀 Run in MATLAB

- **Environment:** **MATLAB** (with Signal Processing Toolbox for `freqz`, `hamming`, `hann`, `spectrogram`)

```matlab
% Open MATLAB in the repository root and run:
FIR_LPF
```

## 📂 Repository Contents

- `FIR_LPF.m` - Complete MATLAB script (filter design, `freqz`, spectrogram, FFT comparison, window length sweep)
- `voice.wav` - 16 kHz speech sample
- `output.jpg` - Generated time/frequency plots
- `CEP REPORT.pdf` - Full 7-page DSP analysis report

## 👤 Author

- **Muhammad Abdul Hadi** (`FA23-BCE-056`) - [Portfolio](https://abdulhadi-portfolio.web.app/) · [GitHub](https://github.com/imcalledhadi) · [LinkedIn](https://www.linkedin.com/in/imcalledhadi/)
