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

## Run in Google Colab

1.  Open `CodeAlpha_Object_Detection_Tracking.ipynb` in Google Colab.
2.  Select **Runtime → Change runtime type** and choose a GPU if
    available.
3.  Run the installation and setup cells.
4.  Run the model-loading and sample-image detection cells.
5.  Upload a short video when prompted.
6.  Run the video-processing cell and review the annotated output.
7.  Launch the Gradio interface to process a video interactively.
8.  Run the export cells to save the tracking summary and frame-level
    results.

## Configuration

The notebook defines configurable detection settings, including: -
Confidence threshold. - Intersection-over-Union (IoU) threshold. -
Tracker configuration (`bytetrack.yaml`). - Maximum number of frames to
process.

Adjust these values in the notebook as needed. Processing time depends
on video resolution, frame count, and the available runtime hardware.

## Complete Project Notebook

The complete executed notebook (500 MB) is available here:

[Download Object Detection and Tracking Notebook]([(https://drive.google.com/file/d/1u9yPTIvrRo39f8bCZxpGayxRZMUYnPPZ/view?usp=drive_link))

The notebook can generate an annotated video, `tracking_summary.json`,
`frame_tracking_results.csv`, and a ZIP package when the relevant cells
are executed.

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
