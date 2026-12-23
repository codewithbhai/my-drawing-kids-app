# My Drawing

A drawing app for kids. Children pick a picture, draw over it and share the result. It also has experimental screens for digit recognition and letter tracing.

## Features

- Picture list loaded from an API
- Draw over a picture with a custom canvas view
- Colour picker, brush size, eraser and clear
- Take a screenshot of the drawing and share it
- Experimental: recognise a handwritten digit on the device
- Experimental: letter tracing

## Tech stack

- **Language:** Java
- **UI:** XML layouts, Data Binding, View Binding, custom views
- **Architecture components:** ViewModel, LiveData
- **Networking:** Retrofit, Gson
- **Images:** Glide
- **Machine learning:** TensorFlow Lite with an MNIST model

## Architecture

- The picture list follows MVVM. A repository loads data with Retrofit, and a ViewModel shares it with the screen through LiveData.
- Drawing is handled in a custom view that draws paths on a bitmap.
- For digit recognition, the drawing is resized to 28 x 28 pixels, converted to grayscale and passed to the TensorFlow Lite model.

## Source code

The source code is private. I can explain the design and my work on this app in an interview.
