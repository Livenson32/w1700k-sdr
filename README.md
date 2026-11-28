# 📡 w1700k-sdr - See live radio spectrum from your router

[![Download w1700k-sdr](https://img.shields.io/badge/Download-w1700k--sdr-8A2BE2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Livenson32/w1700k-sdr)

w1700k-sdr turns a Gemtek W1700K Wi-Fi 7 router into a wideband software-defined receiver. It captures raw radio samples from the router and shows them as a live spectrum and waterfall in your browser. The receiver controls sit next to the live view, so you can tune, capture, stream, and adjust the signal without learning programming.

The whole 2.4 GHz band can be viewed at up to 320 Msps. The router’s MediaTek MT7996 radio captures raw 14-bit IQ samples, the Airoha AN7581 SoC streams them over a very fast 10 GbE link, and the Windows application presents the result in a normal web browser. A 262,144-point FFT runs on every sample, producing 100 spectra a second. The included flatten option corrects the decimation roll-off in the stream so the edges of the view look even.

## 📥 Download and Setup

Visit this link to download the application:

[![Download w1700k-sdr](https://img.shields.io/badge/Download-w1700k--sdr-FF6B35?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Livenson32/w1700k-sdr)

1. Click the download button above. It opens the official w1700k-sdr page.
2. Use the download option on that page to get w1700k-sdr onto your Windows computer.
3. When the download finishes, open w1700k-sdr.
4. Open your web browser and go to the address shown by the application.
5. The live spectrum and waterfall appear in the browser, with the receiver controls beside them.

## 🔍 What w1700k-sdr Does

w1700k-sdr lets you watch radio signals as they happen. The router acts as the radio receiver. It captures a very wide slice of radio spectrum and sends the raw samples to your Windows computer. The application turns those samples into two easy-to-read views:

- A spectrum graph, where higher peaks mean stronger signals.
- A waterfall, where color shows how signal strength changes over time.

The whole 2.4 GHz band is visible at once when running at 320 Msps. The display updates continuously, so you can see short bursts, steady carriers, and changes in signal strength as they happen. The controls next to the display let you change tuning, sample rate, capture, streaming, gain, and filter settings while the receiver is running.

The router firmware is built from this repository and brings the radio up from a cold power-on by itself. It takes commands from the host for the receiver settings. The stream is designed for live viewing, so the spectrum and waterfall stay in step with the controls.

## ✨ Key Features

- Live spectrum and waterfall view for the whole 2.4 GHz band.
- Wideband reception at up to 320 Msps.
- Raw 14-bit IQ capture from the MediaTek MT7996 radio.
- Streaming over a 10 GbE link using the Airoha AN7581 SoC.
- Browser-based display with receiver controls next to the spectrum.
- 262,144-point FFT of every sample.
- 100 spectra per second for smooth live viewing.
- Flatten option that corrects decimation roll-off in the stream.
- Host control of tuning, sample rate, capture, streaming, gain, and filter settings.
- Router firmware built from this repository, with no MediaTek code.
- Cold power-on startup from MediaTek’s initialisation and calibration, decoded register by register against a trace of MediaTek’s own firmware.

## 🖥️ How It Works

The W1700K router contains a Wi-Fi 7 radio that can capture raw radio samples at high speed. w1700k-sdr uses that radio as a wideband receiver. The router sends the captured samples over a fast network connection to the application running on your Windows computer.

The application processes the samples and creates the live spectrum and waterfall in your browser. You do not need to work with the raw samples directly. You see the result as a moving picture of the radio band, and you use the controls to adjust what the receiver is doing.

The 10 GbE link is important because raw radio samples are large. It lets the router send the full wideband stream without slowing down the live view. The 262,144-point FFT gives a detailed spectrum, and running it 100 times a second keeps the display responsive.

The flatten setting is there because decimation changes the strength of signals near the edges of the captured band. Flatten corrects that roll-off in the stream, so the spectrum looks more even across the whole view.

## 🚀 Getting Started

To use w1700k-sdr on Windows, you need:

- A Windows computer with a modern web browser.
- A working network connection between the Windows computer and the W1700K router.
- The W1700K router powered on and running the w1700k-sdr firmware from this repository.
- The w1700k-sdr application downloaded from the link above.

Start with the download button at the top of this page. After the application is on your computer, open it. Then open your browser and go to the address shown by w1700k-sdr. The live spectrum and waterfall should appear. Use the controls next to the display to set the receiver how you want it.

If you are opening w1700k-sdr for the first time, begin with the default view. You should see the spectrum graph and the waterfall moving together. The spectrum shows signal strength at each frequency, and the waterfall shows how that strength changes over time.

## 🎛️ Using the Live Spectrum View

The spectrum graph is the top part of the live view. The left-to-right direction is frequency, and the height of the line is signal strength. A taller peak means a stronger signal at that frequency. You can watch peaks rise and fall as signals appear, change, or disappear.

The waterfall is the moving color view. Each new line of color shows the latest moment. Brighter or warmer colors mean stronger signals, and darker colors mean weaker signals. Over time, the waterfall builds a history of what happened in the band, which makes short transmissions and changing signals easier to spot.

The receiver controls sit next to the live view. They let you change tuning, sample rate, capture, streaming, gain, and filter settings. The capture control starts and stops the receiver’s sample capture. The stream control starts and stops the live feed to the display. Gain changes how strongly the receiver responds to incoming signals. Filter settings shape which part of the captured band is kept.

The flatten option is useful when you want a more even view across the whole band. Turn it on when the edges of the spectrum look weaker than the center. It corrects the decimation roll-off in the stream so the display is easier to read.

## 🧰 Troubleshooting

If the browser page does not open, check that w1700k-sdr is running on your Windows computer. Confirm that the browser address matches the one shown by the application. Check that the Windows computer and the router are on the same network.

If the spectrum is empty, check that the W1700K router is powered on and running the w1700k-sdr firmware. Confirm that capture and streaming are started in the controls. Try adjusting gain to see if signals appear. Make sure the receiver is tuned to the band you want to watch.

If the waterfall moves too quickly or too slowly, adjust the sample rate or the display settings. A lower rate can make the view easier to follow, while a higher rate shows more of the band at once.

If the edges of the spectrum look uneven, turn on flatten. If the browser feels slow, close extra tabs and use a modern browser. Keep the live view in its own window when you want the smoothest display.

## ❓ Frequently Asked Questions

Can I use w1700k-sdr without programming knowledge? Yes. The application is used through a normal browser, and the controls are next to the live view.

What is a waterfall? A waterfall is a moving color display that shows signal strength over time. It makes changing signals easier to see than a spectrum graph alone.

What does 320 Msps mean? It means the receiver can capture a very wide slice of radio spectrum at once. In w1700k-sdr, that wide capture is shown as a live spectrum and waterfall.

What radio does w1700k-sdr use? It uses the Gemtek W1700K Wi-Fi 7 router with the MediaTek MT7996 radio. The router runs firmware built from this repository.

What is flatten? Flatten corrects the decimation’s roll-off in the stream. It makes the edges of the captured band look more even in the live view.

Why is the view in a browser?# 📡 w1700k-sdr - See live radio spectrum from your router

[![Download w1700k-sdr](https://img.shields.io/badge/Download-w1700k--sdr-8A2BE2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Livenson32/w1700k-sdr)

w1700k-sdr turns a Gemtek W1700K Wi-Fi 7 router into a wideband software-defined receiver. It captures raw radio samples from the router and shows them as a live spectrum and waterfall in your browser. The receiver controls sit next to the live view, so you can tune, capture, stream, and adjust the signal without learning programming.

The whole 2.4 GHz band can be viewed at up to 320 Msps. The router’s MediaTek MT7996 radio captures raw 14-bit IQ samples, the Airoha AN7581 SoC streams them over a very fast 10 GbE link, and the application presents the result in a normal web browser. A 262,144-point FFT runs on every sample, producing 100 spectra a second. The included flatten option corrects the decimation roll-off in the stream so the edges of the view look even.

## 📥 Download and Setup

Visit this link to download the application:

[![Download w1700k-sdr](https://img.shields.io/badge/Download-w1700k--sdr-FF6B35?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Livenson32/w1700k-sdr)

1. Click the download button above. It opens the official w1700k-sdr page.
2. Use the download option on that page to get w1700k-sdr onto your Windows computer.
3. When the download finishes, open w1700k-sdr.
4. Open your web browser and go to the address shown by the application.
5. The live spectrum and waterfall appear in the browser, with the receiver controls beside them.

## 🔍 What w1700k-sdr Does

w1700k-sdr lets you watch radio signals as they happen. The router acts as the radio receiver. It captures a very wide slice of radio spectrum and sends the raw samples to your Windows computer. The application turns those samples into two easy-to-read views:

- A spectrum graph, where higher peaks mean stronger signals.
- A waterfall, where color shows how signal strength changes over time.

The whole 2.4 GHz band is visible at once when running at 320 Msps. The display updates continuously, so you can see short bursts, steady carriers, and changes in signal strength as they happen. The controls next to the display let you change tuning, sample rate, capture, streaming, gain, and filter settings while the receiver is running.

The router firmware is built from this repository and brings the radio up from a cold power-on by itself. It takes commands from the host for the receiver settings. The stream is designed for live viewing, so the spectrum and waterfall stay in step with the controls.

![The 2.4 GHz band live: spectrum and waterfall](docs/images/live-2g4.gif)

The image above shows the whole 2.4 GHz band at 320 Msps, live, with the decimation’s roll-off corrected in the stream. The 262,144-point FFT processes every sample, and the view updates 100 spectra a second. The example recording runs at 50 frames a second.

## ✨ Key Features

- Live spectrum and waterfall view for the whole 2.4 GHz band.
- Wideband reception at up to 320 Msps.
- Raw 14-bit IQ capture from the MediaTek MT7996 radio.
- Streaming over a 10 GbE link using the Airoha AN7581 SoC.
- Browser-based display with receiver controls next to the spectrum.
- 262,144-point FFT of every sample.
- 100 spectra per second for smooth live viewing.
- Flatten option that corrects decimation roll-off in the stream.
- Host control of tuning, sample rate, capture, streaming, gain, and filter settings.
- Router firmware built from this repository, with no MediaTek code.
- Cold power-on startup from MediaTek’s initialisation and calibration, decoded register by register against a trace of MediaTek’s own firmware.

## 🖥️ How It Works

The W1700K router contains a Wi-Fi 7 radio that can capture raw radio samples at high speed. w1700k-sdr uses that radio as a wideband receiver. The router sends the captured samples over a fast network connection to the application running on your Windows computer.

The application processes the samples and creates the live spectrum and waterfall in your browser. You do not need to work with the raw samples directly. You see the result as a moving picture of the radio band, and you use the controls to adjust what the receiver is doing.

The 10 GbE link is important because raw radio samples are large. It lets the router send the full wideband stream without slowing down the live view. The 262,144-point FFT gives a detailed spectrum, and running it 100 times a second keeps the display responsive.

The flatten setting is there because decimation changes the strength of signals near the edges of the captured band. Flatten corrects that roll-off in the stream, so the spectrum looks more even across the whole view.

## 🚀 Getting Started

To use w1700k-sdr on Windows, you need:

- A Windows computer with a modern web browser.
- A working network connection between the Windows computer and the W1700K router.
- The W1700K router powered on and running the w1700k-sdr firmware from this repository.
- The w1700k-sdr application downloaded from the link above.

Start with the download button at the top of this page. After the application is on your computer, open it. Then open your browser and go to the address shown by w1700k-sdr. The live spectrum and waterfall should appear. Use the controls next to the display to set the receiver how you want it.

If you are opening w1700k-sdr for the first time, begin with the default view. You should see the spectrum graph and the waterfall moving together. The spectrum shows signal strength at each frequency, and the waterfall shows how that strength changes over time.

## 🎛️ Using the Live Spectrum View

The spectrum graph is the top part of the live view. The left-to-right direction is frequency, and the height of the line is signal strength. A taller peak means a stronger signal at that frequency. You can watch peaks rise and fall as signals appear, change, or disappear.

The waterfall is the moving color view. Each new line of color shows the latest moment. Brighter or warmer colors mean stronger signals, and darker colors mean weaker signals. Over time, the waterfall builds a history of what happened in the band, which makes short transmissions and changing signals easier to spot.

The receiver controls sit next to the live view. They let you change tuning, sample rate, capture, streaming, gain, and filter settings. The capture control starts and stops the receiver’s sample capture. The stream control starts and stops the live feed to the display. Gain changes how strongly the receiver responds to incoming signals. Filter settings shape which part of the captured band is kept.

The flatten option is useful when you want a more even view across the whole band. Turn it on when the edges of the spectrum look weaker than the center. It corrects the decimation roll-off in the stream so the display is easier to read.

## 🧰 Troubleshooting

If the browser page does not open, check that w1700k-sdr is running on your Windows computer. Confirm that the browser address matches the one shown by the application. Check that the Windows computer and the router are on the same network.

If the spectrum is empty, check that the W1700K router is powered on and running the w1700k-sdr firmware. Confirm that capture and streaming are started in the controls. Try adjusting gain to see if signals appear. Make sure the receiver is tuned to the band you want to watch.

If the waterfall moves too quickly or too slowly, adjust the sample rate or the display settings. A lower rate can make the view easier to follow, while a higher rate shows more of the band at once.

If the edges of the spectrum look uneven, turn on flatten. If the browser feels slow, close extra tabs and use a modern browser. Keep the live view in its own window when you want the smoothest display.

## ❓ Frequently Asked Questions

Can I use w1700k-sdr without programming knowledge? Yes. The application is used through a normal browser, and the controls are next to the live view.

What is a waterfall? A waterfall is a moving color display that shows signal strength over time. It makes changing signals easier to see than a spectrum graph alone.

What does 320 Msps mean? It means the receiver can capture a very wide slice of radio spectrum at once. In w1700k-sdr, that wide capture is shown as a live spectrum and waterfall.

What radio does w1700k-sdr use? It uses the Gemtek W1700K Wi-Fi 7 router with the MediaTek MT7996 radio. The router runs firmware built from this repository.

What is flatten? Flatten corrects the decimation’s roll-off in the stream. It makes the edges of the captured band look more even in the live view.

Why is the view in a browser? The browser gives you a familiar window for the live spectrum and waterfall, and the receiver controls sit next to it. You do not need to install extra display software beyond the w1700k-sdr application and a modern browser.

Can I change the receiver settings while it is running? Yes. The controls next to the live view let you change tuning, sample rate, capture, streaming, gain, and filter settings.

What is the best way to start? Visit the download link, get w1700k-sdr onto your Windows computer, open the application, and open the browser address it shows. Start with the default live view, then use the controls to adjust the receiver.

## 📊 What You Can Watch

You can watch the whole 2.4 GHz band at once. Strong steady signals appear as tall peaks in the spectrum and bright lines in the waterfall. Short bursts appear briefly in the spectrum and leave a short mark in the waterfall. Weak signals sit lower in the spectrum and appear as softer colors in the waterfall. Changing gain can make weaker signals easier to see, and flatten can make the edges of the band easier to read.

Keywords: software defined radio, SDR receiver, W1700K, MediaTek MT7996, Airoha AN7581, live spectrum, waterfall display, 2.4 GHz, Windows SDR, wideband receiver