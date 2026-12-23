---
title: Recognizing driver distraction
importance: 3
category: Computer vision
art: vision
description: I compared deep learning models on images of drivers, looking at cues such as hand position and posture.
---
## What can a single image tell us?

A hand away from the wheel or a head turned toward a passenger can offer clues about a driver’s activity. At Florida Atlantic University, I used TensorFlow to compare convolutional networks with and without a bidirectional LSTM layer.

I evaluated the State Farm and American University in Cairo datasets separately and together.

![Training and validation accuracy rise as loss falls on the combined dataset](/assets/img/learning.webp)

## Reading the result

The combined test split reached **99.08% accuracy**. The chart shows training and validation, while the test score came from a separate evaluation. To assess performance on unfamiliar drivers, I would verify that the same drivers never appear on both sides of the split.

This experiment evaluated image classification. My [first-author review](/research/) surveys the broader field of driver monitoring.

[Watch my Three Minute Thesis presentation](https://www.youtube.com/watch?v=ezQxikFTFGs&t=15s)
