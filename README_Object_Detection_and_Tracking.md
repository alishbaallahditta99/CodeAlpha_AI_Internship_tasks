# CodeAlpha Object Detection and Tracking

## Project Overview

An object detection and multi-object tracking demonstration built with
the Ultralytics YOLOv8 model, OpenCV, and the ByteTrack tracker. The
notebook detects objects in video frames, draws annotations, and records
available tracking IDs and detection summaries.

## Features

-   Load a pretrained YOLOv8 nano model (`yolov8n.pt`).
-   Detect objects in an example image.
-   Process an uploaded video frame by frame.
-   Track detected objects across frames using ByteTrack.
-   Annotate output frames with bounding boxes, class labels, and
    available tracking IDs.
-   Export tracking summaries and frame-level detection results.
-   Provide an interactive Gradio interface for video processing.
-   Save outputs to Google Drive and create a ZIP package.

## Technologies

-   Python
-   Ultralytics YOLOv8
-   ByteTrack
-   OpenCV
-   PyTorch
-   Pandas
-   Gradio
-   Google Colab


## Complete Project Notebook

The complete executed notebook (500 MB) is available here:

[Download Object Detection and Tracking Notebook]([(https://drive.google.com/file/d/1u9yPTIvrRo39f8bCZxpGayxRZMUYnPPZ/view?usp=drive_link))



## Important Notes and Limitations

-   The notebook uses a pretrained detector; it does not train YOLOv8
    from scratch.
-   ByteTrack assigns identities across frames, but an object's tracking
    ID may change after occlusion, missed detections, or re-entry.
-   Detection performance depends on the pretrained model, confidence
    settings, video quality, and scene conditions.
-   Google Colab generally processes uploaded video files; local webcam
    access is not guaranteed.
-   Use video footage that you own or are authorized to process.

## Acknowledgements

This project uses the Ultralytics YOLO ecosystem and the ByteTrack
tracking method. Refer to the respective project documentation and
licenses before redistribution or deployment.
