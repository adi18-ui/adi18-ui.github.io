---
layout: page
title: EEG Signal Explorer
description: Interactive EEG visualization and analysis with Streamlit and MNE-Python.
img: assets/img/eeg_signal_explorer.png
importance: 5
category: Engineering
related_publications: false
---

## Overview

EEG Signal Explorer is an interactive web application for loading, visualizing, and analyzing electroencephalography (EEG) recordings. It brings common exploratory signal-processing tools into a single browser interface.

## Features

- Loading standard EEG formats, including EDF, FIF, and BrainVision.
- Reviewing recording metadata, sampling frequency, duration, and channel information.
- Browsing time-domain EEG signals with adjustable scaling, filtering, and bad-channel marking.
- Computing power spectral density (PSD) and spectrograms.
- Exploring frequency-band power using interactive scalp topography maps.
- Exporting findings in a downloadable report.

## Implementation

The application is built using Python, Streamlit, and MNE-Python. The code is organized into separate modules for data loading, overview, signal visualization, frequency analysis, topographical maps, and reporting.

## Resources

- [Live application](https://eeg-signal-explorer.streamlit.app/)
- [Source code](https://github.com/adi18-ui/EEG-Signal-Explorer)
